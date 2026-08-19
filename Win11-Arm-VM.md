<!-- obsidian --><h1 data-heading="DGX Spark (ARM64): Windows 11 ARM64 VM 完整安装教程（已跑通 ✅）">DGX Spark (ARM64): Windows 11 ARM64 VM 完整安装教程（已跑通 ✅）</h1>
<blockquote>
<p><strong>状态：✅ 2026-08-19 跑通，QEMU/KVM + Win11 25H2 ARM64，安装进行到第二阶段。</strong><br>
所有坑均为本机 (DGX Spark / GB10, Ubuntu 24.04, qemu 8.2.2) 实测。</p>
</blockquote>
<hr>
<h2 data-heading="一句话">一句话</h2>
<p><strong><code>-bios QEMU_EFI.fd</code> + Windows ISO 挂 <code>usb-storage</code> + viostor 驱动直接从 virtio-win ISO 装 = 能进安装并能认盘。</strong> 核心三件事：ISO 必须挂 usb-storage（Windows 引导环境原生支持 USB，不支持 virtio-scsi）；TPM 绕过只需 1 条注册表；驱动只从 ISO 直读，别拷贝。</p>
<hr>
<h2 data-heading="前置文件（放 /home/invince/vm/win11/）">前置文件（放 /home/invince/vm/win11/）</h2>

文件 | 来源
-- | --
Win11_25H2_CN_Arm64.iso | Microsoft 下载页选 ARM64，zh-CN (20080)。验 sha256
virtio-win.iso | https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
QEMU_EFI.fd | 包 qemu-efi-aarch64 (2MB, -bios 模式)
win11-arm64.img | qemu-img create win11-arm64.img 60G（raw，≥52GB，25H2 要求）


<p><strong>装完系统后 virtio-win.iso 可以摘</strong>(驱动已进系统,只在重装驱动时才需要)——只留 Win11 ISO,成功率大幅提高。</p>
<p><strong>日常启动:用自动重试脚本(推荐)</strong>——固件对 virtio-blk 驱动注册有概率性竞态(成功=识别为 HD 进系统,失败=当 "UEFI Misc Device" 死循环),单次成功率约 50%,脚本自动检测卡死并重启:</p>
<pre><code class="language-bash"># ~/vm/win11/run-win11-retry.sh  [最大尝试次数, 默认6]
# 原理: 启动单ISO版 -> 每5s采样 /proc/&#x3C;pid>/io 的 read_bytes, 45s内无I/O=卡死 -> 杀掉重试
#       成功时10s内必有I/O(read_bytes > 0)
</code></pre>
<p><strong>手动启动命令(单 ISO)</strong>:</p>
<pre><code class="language-bash">qemu-system-aarch64 -M virt -m 8G -cpu host -smp 8 \
  -bios ./QEMU_EFI.fd -accel kvm \
  -device ramfb \
  -device qemu-xhci -device usb-kbd -device usb-tablet \
  -nic user,model=virtio-net-pci \
  -device usb-storage,drive=install \
  -drive if=none,id=install,format=raw,media=cdrom,file=./Win11_25H2_CN_Arm64.iso \
  -drive if=virtio,id=system,format=raw,file=./win11-arm64.img \
  -display gtk
</code></pre>
<p><strong>两个关键坑</strong>:</p>
<ol>
<li>启动后遇 "Press any key to boot from CD" = 等 ~10s 自动跳硬盘,别按键别杀</li>
<li><strong>系统盘写锁</strong>:如果有旧 qemu 进程没死透,新 QEMU 会秒退报 <code>Failed to get "write" lock</code>——retry 脚本启动前会 <code>pkill -9</code> 清残留;手动跑之前先 <code>pkill -f qemu-system-aarch64</code></li>
</ol>
<p>桌面图标：<code>~/.local/share/applications/win11-vm.desktop</code>（Show Apps → "Windows 11 VM",Exec 指向 <code>run-win11-retry.sh</code>）。</p>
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
<h3 data-heading="❌ 大坑：retry 脚本无限重启（QEMU 秒退的假象）">❌ 大坑：retry 脚本无限重启（QEMU 秒退的假象）</h3>
<p>现象：自动重试脚本每次都"进程退出"，无限循环。看 QEMU 日志才发现真因：</p>
<pre><code>Failed to get "write" lock
Is another process using the image [./win11-arm64.img]?
</code></pre>
<p><strong>根因：旧 qemu 进程没死透（僵尸/残留），占着系统盘 img 的写锁</strong> → 新 QEMU 启动即秒退 → 脚本误判"卡死"无限重启。</p>
<p><strong>教训</strong>：retry 脚本启动前必须 <code>pkill -9 -f qemu-system-aarch64</code> 清残留；检测到进程退出时先看日志（<code>/tmp/win11-qemu-N.log</code>）区分"锁冲突秒退"和"真卡死"。用 <code>fuser -v win11-arm64.img</code> 查谁占锁。</p>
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