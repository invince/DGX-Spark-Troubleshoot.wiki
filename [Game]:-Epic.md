# 问题
- epic没有原生ubuntu arm包, 有第三方的legendary之类的app, 但是有些epic游戏(比如黑神话悟空), 会强制检测是不是epic启动的,所以最完美的方案是通过wine(arm64, 在reddit上搜到,有人甚至可以在手机骁龙芯片上30多帧玩黑神话悟空,所以这个路子是对的)或者wine(x86)+box64/FEX(之类arm转x86). 后者其实是双重转译
- 目前感觉虚幻4的游戏比较轻松可以跑通, epic snap x86版下直接装epic game launcher然后下了玩就行: 测试了最终幻想7 remake, rebirth
- 黑神话虚幻5, 走fex/box64是不行的, 只有走wine arm版才行

# 成功路径
- 目前测下来,最完美的arm64 ubuntu转x86 win的路径是利用steam arm64下的proton experimental arm64版

## 简单教程
### 首先截至(2026-8-19), snap上的steam依旧是 x86 32bit ELF通过FEX转译的, 只认x86 proton, 必须换原生arm64客户端才能配arm64 proton. 目前可以去官方cdn下载
```shell
LATEST_ZIPFILE=$(curl -s https://client-update.steamstatic.com/steam_client_publicbeta_linuxarm64 | grep -E '"file"[[:space:]]+"bins_linuxarm64_linuxarm64.zip' | cut -d '"' -f4)
curl -o ~/Downloads/bins_linuxarm64_linuxarm64.zip "https://client-update.steamstatic.com/${LATEST_ZIPFILE}"
```
### 装三个官方 ARM64 工具：SLR4-arm64 (4185400) + Proton 11.0 ARM64 (4628740) + Proton Experimental (ARM64) (4427310，推荐)，含 snap→标准库注册
### 在steam里安装epic game launcher
下安装包（别用官方 .exe 引导器，签名验证会挂；直接下 MSI）：
```shell
curl -L -o EpicInstaller.msi "https://launcher-public-service-prod06.ol.epicgames.com/launcher/api/installer/download/EpicGamesLauncherInstaller.msi"
```
2. Steam 里加安装器快捷方式：

Steam → 左下角 添加游戏 → 添加非 Steam 游戏 → 浏览
选 EpicInstaller.msi（或填 msiexec.exe），Launch Options 写：
```
PROTON_NO_BWRAP=1 PROTON_NO_ESYNC=1 %command% /i "Z:\<Linux绝对路径>\EpicInstaller.msi"
```
3. 配兼容层：右键该条目 → 属性 → 兼容性 → 勾选 → Proton Experimental (ARM64) → 启动，MSI 装进 compatdata 前缀

4. 装完改指向：把该快捷方式的 Exe 改成装好的
```
Z:\...\compatdata\3175615151\pfx\drive_c\Program Files\Epic Games\Launcher\Portal\Binaries\Win64\EpicGamesLauncher.exe
```
（改 shortcuts.vdf 需完全退出 Steam 再改，运行中会被覆盖）

5. 登录 → 装游戏 → 开玩

装完后记得：EGS 首次启动若崩溃循环 → 禁两处 EOSOVH DLL（教程第 5 节坑 3）。

### 这里要注意, 可能会遇到, 在steam里选epic game launcher, 右键 properties -> compatibility 中无法选中 proton arm64. GUI 配兼容层（注意下拉可能不显示 ARM64 Proton 的坑
- 绕过 GUI：直接调 Proton 的 egs-launch.sh 脚本（EGS 跑通的真实方案）
```shell
#!/bin/bash
# EGS 启动器 — 直接调 Proton Experimental (ARM64) 手动运行 (2026-08-16)
# 绕过 Steam shortcut 机制 (ARM64 客户端 rungameid chdir 解析失败)
# 复用已验证链路: SLR4-arm64 容器 + Proton Experimental (ARM64) + EGS.exe

COMPATDATA="/home/invince/snap/steam/common/.local/share/Steam/steamapps/compatdata/3175615151"
EGS_EXE="$COMPATDATA/pfx/drive_c/Program Files/Epic Games/Launcher/Portal/Binaries/Win64/EpicGamesLauncher.exe"
SLR4="/home/invince/snap/steam/common/.local/share/Steam/steamapps/common/SteamLinuxRuntime_4-arm64"
PROTON="/home/invince/snap/steam/common/.local/share/Steam/steamapps/common/Proton Experimental (ARM64)/proton"

# 从运行中的 X 会话动态获取 DISPLAY / XAUTHORITY
export DISPLAY=$(who | awk '$2 ~ /^:/ {print $2; exit}')
export XAUTHORITY=$(ps -eo args | grep -oP '(?<=-auth )\S+' | head -1)

export STEAM_COMPAT_DATA_PATH="$COMPATDATA"
export STEAM_COMPAT_CLIENT_INSTALL_PATH="/home/invince/snap/steam/common/.local/share/Steam"
export STEAM_COMPAT_LIBRARY_PATHS="/home/invince/snap/steam/common/.local/share/Steam/steamapps"

cd "$SLR4" || exit 1
exec ./_v2-entry-point --verb=run -- "$PROTON" run "$EGS_EXE"
```
### 三个坑：data link / sdkarm64 exit 127 / EOS Overlay 崩溃
坑 1：Assertion Failed: steam data link
现象：启动 ARM64 客户端直接弹这个断言错误，Steam 起不来。

原因：Steam 要求 ~/.steam/steam 这个符号链接指向数据目录，缺失就报错。

修复（指到 snap 的 Steam 数据目录，还能顺带复用已有的游戏库/工具）：

```shell
ln -sfn /home/invince/snap/steam/common/.local/share/Steam /home/invince/.steam/steam
```
坑 2：启动 exit 127
现象：Steam 客户端起来了，但点游戏/EGS 启动瞬间退出，报 exit 127（命令找不到）。

原因：~/.steam/sdkarm64/steam-launch-wrapper 这个启动包装器缺失。而且它靠 /proc/self/exe 找同目录的兄弟文件（steamclient.so 等），只拷 wrapper 一个文件会 exit 255，必须整目录拷。

修复（从 snap 的 linuxarm64 目录补齐）：
```shell
mkdir -p ~/.steam/sdkarm64
cp ~/snap/steam/common/.local/share/Steam/linuxarm64/* ~/.steam/sdkarm64/
```
坑 3：EOS Overlay 崩溃
现象：EGS 启动即崩溃循环（栈：dxgi → d3d11 → EOSOVH-Win64-Shipping.dll 的 EXCEPTION_ILLEGAL_INSTRUCTION）。

原因：新版 EGS 自带的 EOS Overlay（游戏内浮层）在 ARM64 Proton 下非法指令崩溃，连带 EGS 主程序一起挂。

修复：把两处 EOS Overlay DLL 改名禁用（先备份）：
```
# 位置 1：EGS 自己的 Overlay 目录
#   .../Launcher/Portal/Extras/Overlay/EOSOVH-Win64-Shipping.dll → .disabled

# 位置 2：注册表 OverlayPath 指向的 Epic Online Services 目录
#   .../Epic Games/Epic Online Services/managedArtifacts/<hash>/EOSOVH-*.dll → .disabled
```
禁用后 EGS 主窗口正常渲染（实测 1546x791 "Epic Games 启动器"）。

- 验证实际用的是哪个 Proton（DLL symlink 判定，别信 GUI）

