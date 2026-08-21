# （弃坑，waydroid arm64镜像有bug， https://github.com/waydroid/waydroid/issues/2397 ）Waydroid (Android 模拟器) — DGX Spark

## 核心事实

- DGX Spark (ARM64 + NVIDIA GB10) 上以 **LXC 容器**跑 Android (Waydroid 1.6.2, arm64-only VANILLA 镜像, 无 GApps/Play, 用 F-Droid + Aurora Store)
- X11 桌面下靠 **Weston 嵌套 Wayland** 显示; 一键启动 `~/.local/bin/waydroid-launcher`(桌面入口 "Waydroid Launcher")
- 已验证可用组合: **persist 720x1200 + Weston 窗口 720x1232**; 仅 SwiftShader 软渲染 (GPU 转递不可用)
- 已装应用: 微信(Island 双开)、米家、F-Droid、Island 及 LineageOS 基础应用

## 安装与架构

- Waydroid 1.6.2 (apt 安装), 镜像 `waydroid_arm64_only` VANILLA (纯 LineageOS 基础应用)
- 配置: `/var/lib/waydroid/waydroid.prop`(root:644); LXC 配置 `/var/lib/waydroid/lxc/waydroid/config`
- 容器网络: waydroid0 bridge (192.168.240.1/24), dnsmasq 在 host, 容器 DHCP 拿 192.168.240.x
- 容器内数据: `~/.local/share/waydroid/data/` (host 可见)
## 坑 waydroid只认wayland dgx os默认是x11

## 所以，启动方式 (X11 + Weston 嵌套)

桌面有 X11 时 `waydroid show-full-ui` 直接跑会报 "Wayland socket doesn't exist"。launcher 已封装完整逻辑:

```bash
~/.local/bin/waydroid-launcher
```

脚本逻辑 (2026-08 现状):
1. 若 Weston 已在跑 → 直接 `WAYLAND_DISPLAY=wayland-N waydroid show-full-ui`
2. 否则清理 stale wayland socket → 读 waydroid.prop 分辨率 (默认 720x1200) → 启动 `weston --backend=x11-backend.so --width=W --height=H+32`(后台, idle-time=0)
3. 等 Wayland socket 就绪 (≤15s) → 用 Weston 的 socket 启动 `waydroid show-full-ui`

桌面入口: `~/.local/share/applications/waydroid-launcher.desktop` (Show Applications 里 "Waydroid Launcher")。

只跑 APK 不想要全屏 UI: `waydroid app install xxx.apk` / `waydroid app list` / `waydroid app launch <package>` (session 已启动时)。

## 分辨率与显示 (最深的坑)

**hwc geometry 不匹配 = 全线崩溃**: hwcomposer 请求的 xdg_surface geometry 必须**精确等于** Weston 窗口的 maximized state, 差 1px 都崩:

```
E wayland-hwc: xdg_surface geometry (1080 x 2340) does not match the configured maximized state (1024 x 568)
E hwcomposer: *** hwc_wayland_thread: Wayland client was disconnected
```

→ hwc abort → surfaceflinger 崩 → system_server 崩 → **UI 永不显示** (只有 Weston 空桌面)。

**修复公式**: persist 分辨率 W×H, Weston 窗口 `--width=W --height=H+32`(+32 补偿 Weston desktop-shell panel 高度)。已验证 720x1200 + 720x1232。

- **高度上限**: GNOME 限制窗口 ≤ 屏幕可用高度 (1440p 屏约 ≤1273px), 超了照样崩 → 2340/1600 高分在这台机器无解
- 低分辨率本身也是软渲染下流畅的关键

### ⚠️ 2026-08-21 新坑：1080p 屏下 720x1200 超屏 → hwc 崩（已解决 → 720x850）

**症状**：launcher 点了没反应，容器 zygote restarting 循环，logcat 报：
```
wayland-hwc: xdg_surface geometry (720 x 1200) does not match the configured maximized state (825 x 852)
hwcomposer: Wayland client was disconnected → hwc abort → surfaceflinger/system_server 崩
```

**根因**：屏幕从 1440p 换成 **1920x1080** 后，weston 请求 720x1232 **比屏幕还高** → Mutter 强制把窗口缩到 853x950（内容 825x852）→ hwc geometry 不匹配。720x1200 配方只在 1440p 屏有效。

**修复（三处同步）**：分辨率改 720x850（weston 882 总高 < 1080 安全）
1. 容器 persist：`lxc-attach ... -- setprop persist.waydroid.width 720; setprop persist.waydroid.height 850; setprop persist.waydroid.dpi 320`
2. `/var/lib/waydroid/waydroid.prop` 追加三行（**该文件被 make_prop 重写后不保留自定义行**，launcher 读不到会 fallback 720x1200——所以第 3 步必须做）
3. `~/.local/bin/waydroid-launcher` 的 fallback 默认值 `WD_H=1200` → `WD_H=850`（launcher 每次读 waydroid.prop，读不到用默认）
然后 `pkill -x weston` + `waydroid container stop` + 重开 launcher。备份：`waydroid.prop.bak` / `waydroid-launcher.bak`

### ⚠️ 2026-08-21 新坑：waydroid container start 是 D-Bus 守护进程

- `waydroid container start` 注册 `id.waydro.Container` D-Bus 名后进 **mainloop（守护进程）**，不是一次性命令；**SIGTERM/timeout 杀它会执行 stop（连网桥一起拆）**——debug 时别前台跑它
- 残留的 start 进程占着 D-Bus 名 → systemd 服务 `waydroid-container` 注册失败但显示 active → 容器永远不启动（状态机死锁）。排查：`dbus-send --system ... ListNames | grep waydro` 查名占用，`pkill -9` 清残留
- **容器必须由 `waydroid show-full-ui`（session start，带 WAYLAND_DISPLAY）触发启动**——手动 systemd/lxc-start 起的容器缺 wayland 上下文，hwc 必崩

### persist props 的正确改法 (分辨率/DPI)

**⚠️ 直接写 `/var/lib/waydroid/waydroid.prop` 无效**:
1. 该文件每次挂载 rootfs 时被 `make_prop` 整体重写, 自定义行被删
2. `persist.*` 值以 `/data` 为准 (`~/.local/share/waydroid/data/property/persistent_properties`), Android 读过一次即固化

正确改法 (容器运行时, 立即生效并持久化):

```bash
sudo lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- sh -c \
  'setprop persist.waydroid.width 720; setprop persist.waydroid.height 1200; setprop persist.waydroid.dpi 320'
sudo systemctl restart waydroid-container   # 干净重启用新值
```

重置: 停容器后 `rm -f ~/.local/share/waydroid/data/property/persistent_properties`。

## GPU 渲染

**⚠️ 最终结论 (NVIDIA ARM64/GB10): GPU 转递不可用, 保持 SwiftShader 软渲染。**

曾试 `ro.hardware.gralloc=gbm` + `ro.hardware.egl=mesa`: warm 容器碰巧能跑 (假象), **冷启动必崩** (hwc wayland 线程初始化失败)。已回滚。缓解卡顿靠降分辨率, 不是开 GPU。

后果: 3D 游戏 (如 GameHub/黑神话) 软渲染跑不动——游戏场景别指望 Waydroid。

## 网络 (容器 no internet)

**✅ 已解决（2026-08-21 确认）**：米家 App 可连 = 当时已通；2026-08-21 实测容器内 curl https://www.baidu.com → HTTP 200 (1.03s)。当前正常流程：launcher → show-full-ui → session start 自动跑 waydroid-net.sh（建 waydroid0 192.168.240.1/24 + dnsmasq + MASQUERADE）。

**2026-08-21 附加坑**：若 `waydroid0` 网桥不存在（重启后丢失/被拆），容器 lxc-start 报 `Failed to attach veth to bridge waydroid0, bridge doesn't exist`。重建：`sudo /usr/lib/waydroid/data/scripts/waydroid-net.sh start`。另外 `waydroid-forward.service` 从 2026-08-11 起处于 failed（systemd ExecStart 不能解析 `||`，`Bad argument '||'`）——但因 FORWARD policy 是 ACCEPT 实际不影响，可不管或修脚本。

诊断顺序:
1. `dig @192.168.240.1 f-droid.org` — dnsmasq 在 host, 不通则 DNS 问题
2. `cat /proc/sys/net/ipv4/ip_forward` 应为 1
3. `sudo iptables -L FORWARD -n -v` + `-t nat -L POSTROUTING` **+ legacy 表也要看** (`iptables-legacy`, Ubuntu 24.04 双框架坑)

已知坑 (本机实测):
- **Docker FORWARD policy DROP**: host 有 docker 时流量被挡 → 加 FORWARD ACCEPT 规则, 持久化 systemd oneshot `waydroid-forward.service` (`After=docker.service`)
- **legacy/nft 双 netfilter 框架**: waydroid-net.sh 的 MASQUERADE 可能落在 iptables-legacy 表, docker 规则在 nft 表 → 两套都要加规则; 看 FORWARD 链计数器判断流量实际走哪套
- **host→容器 ping 不通是正常** (Android netd 防火墙), 不能据此判断断网

## 冷启动崩溃 (cgroup 只读)

`lxc.mount.auto = cgroup:ro` 时**冷启动必崩** (warm 容器不触发, 极具迷惑性)。dmesg:

```
init: createProcessGroup(1000, 4058) failed for service 'surfaceflinger': Read-only file system
```

修复: `/var/lib/waydroid/lxc/waydroid/config` 里 `cgroup:ro` → `cgroup:rw` (改前 cp 备份)。

## 应用安装与多开

```bash
curl -sL -o /tmp/F-Droid.apk https://f-droid.org/F-Droid.apk
waydroid app install /tmp/F-Droid.apk   # 无需 UI
waydroid app list | grep -i fdroid
```

APK 可靠来源 (本机实测):
- **微信**: 官网 arm64 直链 dldir1v6.qq.com (weixin*_arm64.apk, ~266MB)
- **米家**: 小米商店网页 app.mi.com 取 appId → `curl -sIL https://app.mi.com/download/<appId>` 302 到官方 CDN
- **Island** (双开工具): GitHub release oasisfeng/island
- F-Droid repo 直链对部分包 404 (Island/Shelter/Aurora 不在), 别浪费时间

**多开 (微信双开)**: Island v6.2.1 + Android work profile = 双实例。主实例直接开微信, Island 里创建工作资料后装第二个微信、从 Island 打开。微信不依赖 GMS。

已装 (2026-08 现状, ~/.local/share/applications/waydroid.*.desktop): 微信、米家、Island、F-Droid、计算器、时钟、文件、图库、设置、相机、音乐、日历、浏览器、录音机。

## 调试工具

- **崩溃现场**: `~/.local/share/waydroid/data/tombstones/` (每个崩溃进程一个, 头部 Cmdline + abort 原因 + backtrace) + `data/system/dropbox/`
- **容器内执行任意命令**: `sudo lxc-attach -P /var/lib/waydroid/lxc -n waydroid -- <cmd>` (刚重启时 attach 会 Connection refused, 等 Android 起来再试)
- **容器内 logcat**: `lxc-attach ... -- logcat -d -b main` (崩溃循环太频繁会被滚掉, 先 `logcat -c` 再抓)
- **崩溃链条**: hwc 崩 → surfaceflinger 崩 → system_server 崩。最底层是 hwc, 优先查它的 tombstone
- **Wayland 连接判断**: `sudo ss -xn | grep wayland` (普通用户 ss 看不到 root 进程连接, 空≠没连)
- **截图验证**: `DISPLAY=:1 xwininfo -root -tree | grep -i weston` 拿位置尺寸 → ffmpeg x11grab 截图 → vision
- socket 名可能顽固创建 wayland-1 而非 wayland-0, 名字不重要, show-full-ui 与 weston 一致即可