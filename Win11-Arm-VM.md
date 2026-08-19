# DGX Spark (ARM64): Windows 11 ARM64 VM 完整安装教程（已跑通 ✅）

> **状态：✅ 2026-08-19 跑通，QEMU/KVM + Win11 25H2 ARM64，安装进行到第二阶段。**
> 所有坑均为本机 (DGX Spark / GB10, Ubuntu 24.04, qemu 8.2.2) 实测。

---

## 一句话

**`-bios QEMU_EFI.fd` + Windows ISO 挂 `usb-storage` + viostor 驱动直接从 virtio-win ISO 装 = 能进安装并能认盘。** 核心三件事：ISO 必须挂 usb-storage（Windows 引导环境原生支持 USB，不支持 virtio-scsi）；TPM 绕过只需 1 条注册表；驱动只从 ISO 直读，别拷贝。你需要运气!!! 固件对 virtio-blk 驱动注册有概率性竞态(成功=识别为 HD 进系统,失败=当 "UEFI Misc Device" 死循环),挂两个iso + 硬盘, 你只有三分之一的几率进去

---

## 前置文件（放 /home/invince/vm/win11/）

| 文件 | 来源 |
|---|---|
| `Win11_25H2_CN_Arm64.iso` | Microsoft 下载页选 ARM64，zh-CN (20080)。验 sha256 |
| `virtio-win.iso` | `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso` |
| `QEMU_EFI.fd` | 包 `qemu-efi-aarch64` (2MB, -bios 模式) |
| `win11-arm64.img` | `qemu-img create win11-arm64.img 60G`（raw，**≥52GB**，25H2 要求） |

## 启动命令（安装全程用这一个，已实测可进安装、可装驱动、重启后能继续）

```bash
qemu-system-aarch64 \
  -M virt -m 8G -cpu host -smp 8 \
  -bios ./QEMU_EFI.fd \
  -accel kvm \
  -device ramfb \
  -device qemu-xhci -device usb-kbd -device usb-tablet \
  -nic user,model=virtio-net-pci \
  -device usb-storage,drive=install \
  -drive if=none,id=install,format=raw,media=cdrom,file=./Win11_25H2_CN_Arm64.iso \
  -device usb-storage,drive=virtio-drivers \
  -drive if=none,id=virtio-drivers,format=raw,media=cdrom,file=./virtio-win.iso \
  -drive if=virtio,id=system,format=raw,file=./win11-arm64.img \
  -display gtk
```

## 安装流程（实测步骤）

### 1. TPM 2.0 检查被拦

提示"这台电脑当前不满足 Windows 11 系统要求——该电脑必须支持 TPM 2.0"时:

```
Shift+F10 → reg add HKLM\SYSTEM\Setup\LabConfig /v BypassTPMCheck /t REG_DWORD /d 1 /f
```

- **只需这 1 条**，其余 BypassSecureBoot/CPU/RAM/Storage 全部非必需（实测 2026-08-19）
- 关掉 cmd → 点"上一步" → 再点"我没有产品密钥" → 继续

### 2. 磁盘选择页一开始是空的（正常！）

系统盘 virtio-blk 在 WinPE 里不可见，需要装 viostor 驱动：

```
浏览 → virtio-win ISO (D:) → viostor → w11 → ARM64 → viostor.inf → 安装
```

- **直接从 ISO 读驱动，秒装成功，不需要改系统时间**（见下方"伪诊断"）
- 装完刷新后磁盘出现 → 分区 → 下一步 → 开始复制文件

### 3. 复制文件后重启

安装程序自动重启几次。**如果卡在 TianoCore "Start boot option" 画面**：

- **先判断是慢加载还是真卡死**（skill qemu-arm64-vms 有完整方法）：
  - 查 I/O：`grep -E "read_bytes|rchar" /proc/<qemu-pid>/io`，数值**持续增长** = 慢加载，等 5-15 分钟
  - **read_bytes 冻结 + CPU 空转** = 可能真卡死，重启 VM
- 实测 2026-08-19：重启 VM（原命令原样再跑一次）后直接进入安装界面 42%，**不要改命令**，安装数据已落盘不丢进度

### 3.5 重启卡住的完整说明（2026-08-19 实测,重点！）

**现象**：安装中/OOBE 后重启,80% 概率卡在固件界面,只有 ~20% 能直接过。表现为两种:

1. **"Press any key to boot from CD or DVD....."** ← 最常被误判
   - 这是固件检测到 Win11 ISO（可引导 CD）的 El Torito 提示,**不是卡死**
   - **别按键、别杀**,等 ~10s 自动从硬盘启动（按键反而会重进安装程序）
2. **"Start boot option" 空转**（TianoCore logo + 底部进度条）
   - 固件卡在 USB 设备枚举/慢读 boot.wim,先等 2-3 分钟,仍不动再杀 VM

**根因（2026-08-19 实测,反直觉）**：**固件必须有 USB 存储设备在场,才能正确枚举 virtio-blk 系统盘**。纯硬盘模式(无 USB 存储)固件把 virtio-blk 当 "UEFI Misc Device" 死循环(100% 卡,read_bytes=0 + CPU 空转,实测 3 分钟无进展)。双 ISO/单 ISO 都能认出 `Boot0009 Windows Boot Manager`,但 **USB 存储设备越多,固件枚举越容易概率性失败**(日志可见 `USB HARDDRIVE ... Time out` / `Not Found`),所以**单 ISO 最优**。

### 4. 装完 → OOBE

- OOBE 要求联网 → Shift+F10 → `oobe\bypassnro` → 此时会重启, 重启依旧有概率卡, 卡的话就是关了,然后重启运行命令. 不卡应该先是 Press any key to boot from CD or DVD, 然后进入安装界面后, 选"我没有 Internet 连接" → 本地账户
- 进桌面后：设备管理器 → 以太网控制器 → 从 virtio-win ISO 装 `NetKVM\w11\ARM64` 驱动才有网络

### 5. 最终启动方案（还需要优化,目前成功率只有50%）

**配置演进（全部实测）**：

| 配置 | 结果 |
|---|---|
| 双 ISO(Win11 + virtio-win) | ✅ 能进系统,但 USB 枚举设备多,概率卡(~50%) |
| 纯硬盘(无 USB) | ❌ **100% 卡死**——固件必须有 USB 存储设备在场才能正确枚举 virtio-blk 系统盘 |
| **单 ISO(只留 Win11)** | ✅ **最佳平衡**——USB 枚举设备减半,实测第一次就成功 |

**装完系统后 virtio-win.iso 可以摘**(驱动已进系统,只在重装驱动时才需要)——只留 Win11 ISO,成功率大幅提高。

**日常启动:用自动重试脚本(推荐)**——固件对 virtio-blk 驱动注册有概率性竞态(成功=识别为 HD 进系统,失败=当 "UEFI Misc Device" 死循环),单次成功率约 50%,脚本自动检测卡死并重启:

```bash
# ~/vm/win11/run-win11-retry.sh  [最大尝试次数, 默认6]
# 原理: 启动单ISO版 -> 每5s采样 /proc/<pid>/io 的 read_bytes, 45s内无I/O=卡死 -> 杀掉重试
#       成功时10s内必有I/O(read_bytes > 0)
```

**手动启动命令(单 ISO)**:

```bash
qemu-system-aarch64 -M virt -m 8G -cpu host -smp 8 \
  -bios ./QEMU_EFI.fd -accel kvm \
  -device ramfb \
  -device qemu-xhci -device usb-kbd -device usb-tablet \
  -nic user,model=virtio-net-pci \
  -device usb-storage,drive=install \
  -drive if=none,id=install,format=raw,media=cdrom,file=./Win11_25H2_CN_Arm64.iso \
  -drive if=virtio,id=system,format=raw,file=./win11-arm64.img \
  -display gtk
```

**两个关键坑**:
1. 启动后遇 "Press any key to boot from CD" = 等 ~10s 自动跳硬盘,别按键别杀
2. **系统盘写锁**:如果有旧 qemu 进程没死透,新 QEMU 会秒退报 `Failed to get "write" lock`——retry 脚本启动前会 `pkill -9` 清残留;手动跑之前先 `pkill -f qemu-system-aarch64`

桌面图标：`~/.local/share/applications/win11-vm.desktop`（Show Apps → "Windows 11 VM",Exec 指向 `run-win11-retry.sh`）。

---

## 踩坑记录（全部实测）

### ❌ 伪诊断 1：viostor 签名证书过期（已推翻）

- 现象：8-18 装驱动报 0xC0000490 + 改时间才能装 → 当时误判为"证书 2025-10-08 过期，需 date 09-15-2025"
- **真相**：0xC0000490 = STATUS_PNP_NO_COMPAT_DRIVERS（PnP 找不到兼容驱动的**通用**拒绝码）；viostor.cat 带 RFC3161 时间戳 2025-08-24（证书有效期内），Windows 认时间戳，系统时间 2026 不影响
- **验证**：8-19 不改日期、直接从 ISO 装 viostor，秒装成功
- **真正的嫌疑**：8-18 那次驱动是从 ISO **拷贝到 USB 安装盘**再装的，拷贝损坏 → 哈希不过 → 拒载。教训：驱动只从 ISO 直读

### ❌ 伪诊断 2：img vs qcow2 影响驱动安装（无关）

- raw img 和 qcow2 暴露给 guest 的是同一个 virtio-blk-pci 设备（PCI\VEN_1AF4&DEV_1001），格式只是 QEMU host 侧存储方式，Windows 不可见
- 0xC0000490 发生在 WinPE 碰系统盘数据之前，磁盘格式连参与的机会都没有

### ❌ 大坑：重启后卡死时乱改命令（8-19 晚踩了 1 小时）

卡 "Start boot option" 后我依次试了：加 `virtio-gpu-pci`、去掉 Win11 ISO、换 pflash AAVMF（ms/no-secboot）、加 bootindex——**全部更糟**：
- 加 virtio-gpu-pci → 固件卡 `Boot0001 "UEFI Misc Device"`（**2MB QEMU_EFI.fd 缺 virtio-gpu 驱动**，固件把 virtio-gpu 当未知设备尝试启动 → 死循环）
- 去掉 Win11 ISO → 启动项顺序变了，固件枚举混乱
- 换 AAVMF pflash → 同样卡 "UEFI Misc Device"

**结论：卡住时原命令原样重启即可，千万别加 virtio-gpu-pci 或改固件。**（gist 里能同时用 ramfb+virtio-gpu 是因为它用的是 openSUSE 的 qemu-uefi-aarch64.bin 固件，Ubuntu 的 QEMU_EFI.fd 不支持）

### ❌ 大坑：retry 脚本无限重启（QEMU 秒退的假象）

现象：自动重试脚本每次都"进程退出"，无限循环。看 QEMU 日志才发现真因：

```
Failed to get "write" lock
Is another process using the image [./win11-arm64.img]?
```

**根因：旧 qemu 进程没死透（僵尸/残留），占着系统盘 img 的写锁** → 新 QEMU 启动即秒退 → 脚本误判"卡死"无限重启。

**教训**：retry 脚本启动前必须 `pkill -9 -f qemu-system-aarch64` 清残留；检测到进程退出时先看日志（`/tmp/win11-qemu-N.log`）区分"锁冲突秒退"和"真卡死"。用 `fuser -v win11-arm64.img` 查谁占锁。

### 已知但未踩的坑（skill qemu-arm64-vms）

- `-cpu max` 固件死锁 → 用 `-cpu host`；`-cpu neoverse-n1` 在 Grace-class KVM 上 Invalid argument
- pflash 大小必须匹配：AAVMF_CODE.fd (64MB) 配 AAVMF_VARS.fd (64MB)；QEMU_EFI.fd (2MB) 是 -bios 模式
- VNC 显示号陷阱：`-vnc 127.0.0.1:5901` = 监听 11801
- libvirt 会 mangled USB CD-ROM（removable:false 被固件当硬盘）→ 用裸 qemu

---

## 参考

- virtio-win 官方 KB: https://github.com/virtio-win/virtio-win.github.io/blob/main/Knowledge-Base/Windows-arm64-vm-using-qemu.md
- vogtinator gist（社区权威配方）: https://gist.github.com/Vogtinator/293c4f90c5e92838f7e72610725905fd
- Hermes skill: `qemu-arm64-vms`（含驱动加载 debug、HMP socket、键盘注入等）
