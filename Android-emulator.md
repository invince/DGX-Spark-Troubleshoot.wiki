# Android 模拟器 — DGX Spark (QEMU + LineageOS VM)

> **2026-08-21 起用方案**：waydroid 已弃（ARM64 镜像级 codec bug，见下方存档），改用 **QEMU/KVM 全虚拟机** 跑 LineageOS 23.2 (Android 16)。WebView/网页/Google Play 全部正常。

## 核心事实

- DGX Spark (ARM64 + NVIDIA GB10) 上以 **QEMU/KVM 全虚拟机** 跑 Android
- 镜像: [jqssun/android-lineage-qemu](https://github.com/jqssun/android-lineage-qemu) `UTM-VM-lineage-23.2-20260804-jqssun-virtio_arm64only.zip`
- KVM 加速 (物理机 + GB10 ARM VHE); **8GB RAM / 8 vCPU**; SwiftShader 软渲染 (NVIDIA 无 mesa virgl, 3D 加速不可用)
- 已装应用: F-Droid、Aurora Store (匿名登录 Google Play)、米家 (Xiaomi Home)、Island (双开米家)、Terminator
- 分辨率: 通过 **LineageOS 启动项 (Boot menu)** 设置 (如 1024x768 / 720x1280 / 1920x1080)

## 文件位置

| 项 | 路径 |
|---|---|
| VM 数据 | `~/vm/lineage/LineageOS_on_arm64.utm/Data/` (vda.qcow2 系统, vdb.qcow2 数据) |
| 启动脚本 | `~/vm/lineage/run-lineage.sh` |
| 启动器脚本 | `~/.local/bin/start-android-vm.sh` (智能: 已运行则激活窗口) |
| 开始菜单图标 | `~/.local/share/applications/Android-VM.desktop` (Name="Android VM", Android 图标) |
| 下载缓存 | `~/vm/lineage/lineage-vm.zip` (1.1GB, 已删) |

## 启动方式

**开始菜单 (Show Applications) 搜 "Android VM"** 点击，或命令行:
```bash
~/.local/bin/start-android-vm.sh
```
- VM 已运行 → 直接激活 QEMU 窗口 (不重启)
- VM 未运行 → 启动 run-lineage.sh

直接跑底层: `cd ~/vm/lineage && bash run-lineage.sh`

## run-lineage.sh 关键参数 (QEMU)

```bash
qemu-system-aarch64 \
  -machine virt,gic-version=3 \
  -cpu host -accel kvm \
  -m 8192 -smp 8 \
  -device virtio-blk-pci,drive=vda,bootindex=0 \
  -device virtio-blk-pci,drive=vdb,bootindex=1 \
  -device virtio-net-pci,netdev=net0 \
  -netdev user,id=net0,hostfwd=tcp:0.0.0.0:5555-:5555,hostfwd=tcp:0.0.0.0:5554-:5554 \
  -device usb-ehci,id=usb-bus \
  -device usb-tablet,bus=usb-bus.0 \
  -device usb-kbd,bus=usb-bus.0 \
  -device virtio-serial -device virtio-rng-pci \
  -chardev socket,id=charconsole,path=/tmp/lineage-console.sock,server=on,wait=off \
  -serial chardev:charconsole \
  -device virtio-gpu-pci -display gtk,gl=off \
  -drive if=pflash,unit=0,file=/usr/share/AAVMF/AAVMF_CODE.fd,format=raw,readonly=on \
  -monitor unix:/tmp/lineage-mon.sock,server,nowait -pidfile /tmp/lineage-qemu.pid
```

## 装 APK / Google Play 应用

用 **Aurora Store** (F-Droid 里装) 匿名登录 Google Play 下载。

- **"app not supported" 报错** → Aurora 设置里**设备伪装 (Device Spoofing) 改成 Pixel**，绕过未认证设备检测 (QEMU 设备未过 Google 认证)
- 安装方式可选 Session Installer (系统安装器失败时)
- 米家: `com.xiaomi.smarthome`; Island: `com.oasisfeng.island`

## 分辨率调整

在 **LineageOS 启动项 (Boot menu)** 里设置 (如 1024x768 / 720x1280 / 1920x1080)。QEMU `virtio-gpu xres/yres` 会被 Android SurfaceFlinger 覆盖，改这里无效。

X 窗口大小: `xdotool windowsize <WID> W H` (受宿主屏幕 1920x1080 限制)。

## 已知坑 / 教训

- **必须 `usb-kbd`**: 只加 usb-tablet (鼠标) 会没有键盘输入设备 → 物理键盘打不进字
- **`usb-tablet` + `usb-mouse` 冲突**: 两个同时挂 → 鼠标偏移打架。只留 usb-tablet (绝对坐标)
- **console shell**: Android console (ttyAMA0) 需内核参数 `console=ttyAMA0` 才有 shell; 官方镜像默认没有, serial 只有内核日志。拿不到 root shell → **装 app 别指望 shell, 用 Aurora Store + 窗口操作**
- **adb 不稳**: adbd 被 init.usb.configfs 反复 kill (QEMU 无 USB gadget), tcp 5555 常 offline。别依赖 adb, 用窗口 + Aurora Store
- **8GB + highmem=off 冲突**: 官方 `-machine virt,highmem=off` 限制 32 位寻址, >4GB 内存会报错 `Addressing limited to 32 bits`。要 8GB 就**去掉 highmem=off**
- **chardev 类型**: 是 `socket` 不是 `unix` (报 `'unix' is not a valid char driver name`)
- **efi_vars.fd 尺寸**: UTM 打包的 327KB vs 本机 64MB AAVMF_VARS 不匹配 (报 `device requires 67108864 bytes`) → 用标准 64MB AAVMF_VARS.fd
- **官方 QEMU_OPTS 用 `-cpu host`** (非 max)、`-machine virt,gic-version=3`。官方 `-m 2048` 是给 2GB 设计的

## ADB (不可靠但可用方式)

`adb connect 127.0.0.1:5555` — 有时能连 (boot 早期), 多数 offline。能连时可用 `adb shell wm size` 改分辨率。

---

# 【存档】Waydroid 弃坑记录 (2026-08-21 已移除)

> waydroid 因**镜像级 bug** 致 WebView/网页不可用，已被上述 QEMU VM 方案取代。系统残留 (apt、`/var/lib/waydroid`、`~/.local/share/waydroid`、launcher、services、skills) 已全部删除。issue: https://github.com/waydroid/waydroid/issues/2397

## 弃坑根因 (供参考)

**症状**: WebView 白屏、F-Droid 正常、米家/网页 app 打不开。

**根因因果链**:
```
waydroid ARM64 VANILLA 镜像 (2026-04-03, 已是最新)
  ├─ vintf manifest 声明了 android.hardware.media.omx 1.0   ← 有声明
  └─ vendor 里根本没有 omx service 二进制/rc 文件            ← 无实现
        ↓
mediaserver 启动时 OmxInfoBuilder 无条件 getService(IOmxStore)
  → hwservicemanager 尝试 lazy start → 失败 (0x20)
  → 无限等待 (retry)
  → getCodecList 永不返回
  → media.module ANR 循环 → FUSE 崩 → WebView 死
```

- 为何 ccodec=1 无效: ccodec 只控制 Codec2InfoBuilder; OmxInfoBuilder 无条件执行
- 为何删 manifest 无效: 源码实锤 hwservicemanager `lookup` 查运行时注册表, 与 manifest 无关; 客户端 `getService(retry=true)` 无限重试
- 为何无人报告: ARM64-only + VANILLA + waydroid 1.6.2 + DGX Spark 的小众组合
