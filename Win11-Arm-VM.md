<!-- obsidian --><h1 data-heading="DGX Spark (ARM64): Windows 11 ARM64 VM 完整安装教程（已跑通 ✅）">DGX Spark (ARM64): Windows 11 ARM64 VM 完整安装教程（已跑通 ✅）</h1>
<blockquote>
<p><strong>状态：✅ 2026-08-19 跑通，QEMU/KVM + Win11 25H2 ARM64，安装进行到第二阶段。</strong><br>
所有坑均为本机 (DGX Spark / GB10, Ubuntu 24.04, qemu 8.2.2) 实测。</p>
</blockquote>
<hr>
<h2 data-heading="一句话">一句话</h2>
<p><strong><code>-bios QEMU_EFI.fd</code> + Windows ISO 挂 <code>usb-storage</code> + viostor 驱动直接从 virtio-win ISO 装 = 能进安装并能认盘。</strong> 核心三件事：ISO 必须挂 usb-storage（Windows 引导环境原生支持 USB，不支持 virtio-scsi）；TPM 绕过只需 1 条注册表；驱动只从 ISO 直读，别拷贝。然后你需要运气 !!! </p>
<hr>
<h2 data-heading="前置文件（放 /home/invince/vm/win11/）">前置文件（放 /home/invince/vm/win11/）</h2>

文件 | 来源
-- | --
Win11_25H2_CN_Arm64.iso | Microsoft 下载页选 ARM64，zh-CN (20080)。验 sha256
virtio-win.iso | https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
QEMU_EFI.fd | 包 qemu-efi-aarch64 (2MB, -bios 模式)
win11-arm64.img | qemu-img create win11-arm64.img 60G（raw，≥52GB，25H2 要求）


<h2 data-heading="启动命令（安装全程用这一个，已实测可进安装、可装驱动、重启后能继续）">启动命令（安装全程用这一个，已实测可进安装、可装驱动、重启后能继续）</h2>
<pre><code class="language-bash">qemu-system-aarch64 \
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
</code></pre>
<h2 data-heading="安装流程（实测步骤）">安装流程（实测步骤）</h2>
<h3 data-heading="1. TPM 2.0 检查被拦">1. TPM 2.0 检查被拦</h3>
<p>提示"这台电脑当前不满足 Windows 11 系统要求——该电脑必须支持 TPM 2.0"时:</p>
<pre><code>Shift+F10 → reg add HKLM\SYSTEM\Setup\LabConfig /v BypassTPMCheck /t REG_DWORD /d 1 /f
</code></pre>
<ul>
<li><strong>只需这 1 条</strong>，其余 BypassSecureBoot/CPU/RAM/Storage 全部非必需（实测 2026-08-19）</li>
<li>关掉 cmd → 点"上一步" → 再点"我没有产品密钥" → 继续</li>
</ul>
<h3 data-heading="2. 磁盘选择页一开始是空的（正常！）">2. 磁盘选择页一开始是空的（正常！）</h3>
<p>系统盘 virtio-blk 在 WinPE 里不可见，需要装 viostor 驱动：</p>
<pre><code>浏览 → virtio-win ISO (D:) → viostor → w11 → ARM64 → viostor.inf → 安装
</code></pre>
<ul>
<li><strong>直接从 ISO 读驱动，秒装成功，不需要改系统时间</strong>（见下方"伪诊断"）</li>
<li>装完刷新后磁盘出现 → 分区 → 下一步 → 开始复制文件</li>
</ul>
<h3 data-heading="3. 复制文件后重启">3. 复制文件后重启</h3>
<p>安装程序自动重启几次。<strong>如果卡在 TianoCore "Start boot option" 画面</strong>：</p>
<ul>
<li><strong>先判断是慢加载还是真卡死</strong>（skill qemu-arm64-vms 有完整方法）：
<ul>
<li>查 I/O：<code>grep -E "read_bytes|rchar" /proc/&#x3C;qemu-pid>/io</code>，数值<strong>持续增长</strong> = 慢加载，等 5-15 分钟</li>
<li><strong>read_bytes 冻结 + CPU 空转</strong> = 可能真卡死，重启 VM</li>
</ul>
</li>
<li>实测 2026-08-19：重启 VM（原命令原样再跑一次）后直接进入安装界面 42%，<strong>不要改命令</strong>，安装数据已落盘不丢进度</li>
</ul>
<h3 data-heading="3.5 重启卡住的完整说明（2026-08-19 实测,重点！）">3.5 重启卡住的完整说明（2026-08-19 实测,重点！）</h3>
<p><strong>现象</strong>：安装中/OOBE 后重启,80% 概率卡在固件界面,只有 ~20% 能直接过。表现为两种:</p>
<ol>
<li><strong>"Press any key to boot from CD or DVD....."</strong> ← 最常被误判
<ul>
<li>这是固件检测到 Win11 ISO（可引导 CD）的 El Torito 提示,<strong>不是卡死</strong></li>
<li><strong>别按键、别杀</strong>,等 ~10s 自动从硬盘启动（按键反而会重进安装程序）</li>
</ul>
</li>
<li><strong>"Start boot option" 空转</strong>（TianoCore logo + 底部进度条）
<ul>
<li>固件卡在 USB 设备枚举/慢读 boot.wim,先等 2-3 分钟,仍不动再杀 VM</li>
</ul>
</li>
</ol>
<p><strong>根因（2026-08-19 实测,反直觉）</strong>：<strong>固件必须有 USB 存储设备在场,才能正确枚举 virtio-blk 系统盘</strong>。双 ISO 模式固件认出 <code>Boot0009 Windows Boot Manager</code> 正常引导;纯硬盘模式(无 USB 存储)固件把 virtio-blk 当 "UEFI Misc Device" 死循环(100% 卡,read_bytes=0 + CPU 空转,实测 3 分钟无进展)。<strong>"摘 ISO = 根治" 是错误结论,恰恰相反:两个 ISO 必须一直挂着</strong>。</p>
<h3 data-heading="4. 装完 → OOBE">4. 装完 → OOBE</h3>
<ul>
<li>OOBE 要求联网 → Shift+F10 → <code>oobe\bypassnro</code> → 此时会重启, 重启依旧有概率卡, 卡的话就是关了,然后重启运行命令. 不卡应该先是 Press any key to boot from CD or DVD, 然后进入安装界面后, 选"我没有 Internet 连接" → 本地账户</li>
<li>进桌面后：设备管理器 → 以太网控制器 → 从 virtio-win ISO 装 <code>NetKVM\w11\ARM64</code> 驱动才有网络</li>
</ul>
<h3 data-heading="5. 最终启动命令（永久使用,就是安装命令本身）">5. 最终启动命令（永久使用,就是安装命令本身）</h3>
<p><strong>双 ISO 必须一直挂着</strong>——这是唯一可用配置(两次实测成功进系统)。纯硬盘模式 100% 卡死(固件把 virtio-blk 当 "UEFI Misc Device"),不要摘 ISO:</p>
<pre><code class="language-bash">qemu-system-aarch64 -M virt -m 8G -cpu host -smp 8 \
  -bios ./QEMU_EFI.fd -accel kvm \
  -device ramfb \
  -device qemu-xhci -device usb-kbd -device usb-tablet \
  -nic user,model=virtio-net-pci \
  -device usb-storage,drive=install \
  -drive if=none,id=install,format=raw,media=cdrom,file=./Win11_25H2_CN_Arm64.iso \
  -device usb-storage,drive=virtio-drivers \
  -drive if=none,id=virtio-drivers,format=raw,media=cdrom,file=./virtio-win.iso \
  -drive if=virtio,id=system,format=raw,file=./win11-arm64.img \
  -display gtk
</code></pre>
<p>启动后遇 "Press any key to boot from CD" = 等 ~10s 自动跳硬盘,别按键别杀。</p>
<p>桌面图标：<code>~/.local/share/applications/win11-vm.desktop</code>（Show Apps 里点 "Windows 11 VM" 启动），脚本 <code>~/vm/win11/run-win11-final.sh</code>。</p>
<hr>
<h2 data-heading="踩坑记录（全部实测）">踩坑记录（全部实测）</h2>
<h3 data-heading="❌ 伪诊断 1：viostor 签名证书过期（已推翻）">❌ 伪诊断 1：viostor 签名证书过期（已推翻）</h3>
<ul>
<li>现象：8-18 装驱动报 0xC0000490 + 改时间才能装 → 当时误判为"证书 2025-10-08 过期，需 date 09-15-2025"</li>
<li><strong>真相</strong>：0xC0000490 = STATUS_PNP_NO_COMPAT_DRIVERS（PnP 找不到兼容驱动的<strong>通用</strong>拒绝码）；viostor.cat 带 RFC3161 时间戳 2025-08-24（证书有效期内），Windows 认时间戳，系统时间 2026 不影响</li>
<li><strong>验证</strong>：8-19 不改日期、直接从 ISO 装 viostor，秒装成功</li>
<li><strong>真正的嫌疑</strong>：8-18 那次驱动是从 ISO <strong>拷贝到 USB 安装盘</strong>再装的，拷贝损坏 → 哈希不过 → 拒载。教训：驱动只从 ISO 直读</li>
</ul>
<h3 data-heading="❌ 伪诊断 2：img vs qcow2 影响驱动安装（无关）">❌ 伪诊断 2：img vs qcow2 影响驱动安装（无关）</h3>
<ul>
<li>raw img 和 qcow2 暴露给 guest 的是同一个 virtio-blk-pci 设备（PCI\VEN_1AF4&#x26;DEV_1001），格式只是 QEMU host 侧存储方式，Windows 不可见</li>
<li>0xC0000490 发生在 WinPE 碰系统盘数据之前，磁盘格式连参与的机会都没有</li>
</ul>
<h3 data-heading="❌ 大坑：重启后卡死时乱改命令（8-19 晚踩了 1 小时）">❌ 大坑：重启后卡死时乱改命令（8-19 晚踩了 1 小时）</h3>
<p>卡 "Start boot option" 后我依次试了：加 <code>virtio-gpu-pci</code>、去掉 Win11 ISO、换 pflash AAVMF（ms/no-secboot）、加 bootindex——<strong>全部更糟</strong>：</p>
<ul>
<li>加 virtio-gpu-pci → 固件卡 <code>Boot0001 "UEFI Misc Device"</code>（<strong>2MB QEMU_EFI.fd 缺 virtio-gpu 驱动</strong>，固件把 virtio-gpu 当未知设备尝试启动 → 死循环）</li>
<li>去掉 Win11 ISO → 启动项顺序变了，固件枚举混乱</li>
<li>换 AAVMF pflash → 同样卡 "UEFI Misc Device"</li>
</ul>
<p><strong>结论：卡住时原命令原样重启即可，千万别加 virtio-gpu-pci 或改固件。</strong>（gist 里能同时用 ramfb+virtio-gpu 是因为它用的是 openSUSE 的 qemu-uefi-aarch64.bin 固件，Ubuntu 的 QEMU_EFI.fd 不支持）</p>
<h3 data-heading="已知但未踩的坑（skill qemu-arm64-vms）">已知但未踩的坑（skill qemu-arm64-vms）</h3>
<ul>
<li><code>-cpu max</code> 固件死锁 → 用 <code>-cpu host</code>；<code>-cpu neoverse-n1</code> 在 Grace-class KVM 上 Invalid argument</li>
<li>pflash 大小必须匹配：AAVMF_CODE.fd (64MB) 配 AAVMF_VARS.fd (64MB)；QEMU_EFI.fd (2MB) 是 -bios 模式</li>
<li>VNC 显示号陷阱：<code>-vnc 127.0.0.1:5901</code> = 监听 11801</li>
<li>libvirt 会 mangled USB CD-ROM（removable:false 被固件当硬盘）→ 用裸 qemu</li>
</ul>
<hr>
<h2 data-heading="参考">参考</h2>
<ul>
<li>virtio-win 官方 KB: <a href="https://github.com/virtio-win/virtio-win.github.io/blob/main/Knowledge-Base/Windows-arm64-vm-using-qemu.md" class="external-link" target="_blank" rel="noopener nofollow">https://github.com/virtio-win/virtio-win.github.io/blob/main/Knowledge-Base/Windows-arm64-vm-using-qemu.md</a></li>
<li>vogtinator gist（社区权威配方）: <a href="https://gist.github.com/Vogtinator/293c4f90c5e92838f7e72610725905fd" class="external-link" target="_blank" rel="noopener nofollow">https://gist.github.com/Vogtinator/293c4f90c5e92838f7e72610725905fd</a></li>
<li>Hermes skill: <code>qemu-arm64-vms</code>（含驱动加载 debug、HMP socket、键盘注入等）</li>
</ul>