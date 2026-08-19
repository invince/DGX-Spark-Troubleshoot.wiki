<html>
<body>
<!--StartFragment-->
<!-- obsidian --><h1 data-heading="DGX Spark (ARM64): Eden Switch 模拟器完整方案（已跑通 ✅）">DGX Spark (ARM64): Eden Switch 模拟器完整方案（已跑通 ✅）</h1>
<blockquote>
<p><strong>状态：✅ 2026-08-15 跑通，Echoes of Wisdom 60 FPS 稳定。</strong><br>
成功配置见"第一部分"，历史问题与坑见"第二部分"。</p>
</blockquote>
<hr>
<h1 data-heading="第一部分：成功路径（2026-08-15 实测）">第一部分：成功路径（2026-08-15 实测）</h1>
<h2 data-heading="一句话">一句话</h2>
<p><strong>Eden 模拟器（原生 aarch64，Vulkan）+ 正确 keys + Dynarmic 单核配置 = Switch 游戏可玩。</strong><br>
关键配置：CPU backend 必须从默认的 <strong>NCE 切成 Dynarmic</strong>（NCE 在 GB10 上会 Unmapped 崩溃），且<strong>单核 + CPU accuracy Accurate</strong>（Dynarmic 多核会 <code>assert !is_executing</code> 崩）。</p>
<h2 data-heading="验证结果">验证结果</h2>
<ul>
<li><strong>The Legend of Zelda: Echoes of Wisdom</strong>（<code>01008CF01BAAC000</code>，XCI 5.8G）：<strong>60 FPS 稳定</strong></li>
<li>解密 ✓ / 加载 ✓ / Vulkan 渲染 ✓（GB10，驱动 580.173.2.0，Vulkan 1.4.312）</li>
</ul>
<h2 data-heading="成功配置（qt-config.ini）">成功配置（qt-config.ini）</h2>
<pre><code>[Cpu]
cpu_backend\default=false
cpu_backend=0                    # 0 = Dynarmic（默认 1 = NCE，会崩）
use_multi_core\default=false
use_multi_core=false             # 必须单核
cpu_accuracy\default=false
cpu_accuracy=Accurate            # 配合 Dynarmic 稳定

[Renderer]
use_asynchronous_shaders\default=false
use_asynchronous_shaders=true    # 异步着色器编译，防 0fps 卡死
shader_feedback\default=false
shader_feedback=true             # 8/8 0fps 问题的修复项
</code></pre>
<blockquote>
<p><strong>改配置的坑</strong>：Eden 的 qt-config.ini 用 <code>key\default=true</code> 标记"用户是否改过"。<br>
<strong>只改 value 不生效</strong>——启动时会把仍标 <code>default=true</code> 的键重置回默认值（O_TRUNC 整个重写）。<br>
必须<strong>两行一起改</strong>：<code>xxx\default=false</code> + <code>xxx=新值</code>（等价 GUI 操作）。Eden 运行中不能改，会覆盖。</p>
</blockquote>
<h2 data-heading="快速开始">快速开始</h2>

```
# 1. keys（解密必需，无 keys 报 "Derivation Components Missing"）
mkdir -p ~/.local/share/eden/keys
curl -sL -o ~/.local/share/eden/keys/prod.keys \
  "https://github.com/yeoyck/switch-prodkeys/raw/main/prod.keys"

# 2. 装/更新 Eden（AppImage，v0.2.1 2026-06 发布，源是 Gitea 自托管不是 GitHub）
#    https://stable.eden-emu.dev/  → 下载 Eden-Linux-aarch64.AppImage 之类

# 3. 加游戏目录：打开 Eden → 双击中央区域 → 选含 .nsp/.xci/.nca 的文件夹

# 4. 改 CPU 后端（GUI：Emulation → Configure，或按上面直接改 ini，必须两行一起改）
#    NCE → Dynarmic，单核，Accurate

# 5. 验证
tail ~/.local/share/eden/log/eden_log.txt   # 无 Unmapped 错误 = OK
```

<h2 data-heading="关键路径">关键路径</h2>

项 | 路径
-- | --
配置 | ~/.config/eden/qt-config.ini
keys | ~/.local/share/eden/keys/prod.keys（+ title.keys，DLC 用）
日志 | ~/.local/share/eden/log/eden_log.txt（启动日志 eden_launch.log）
NAND | ~/.local/share/eden/nand/（模拟系统盘）
SD 卡 | ~/.local/share/eden/sdmc/（用户数据）
着色器缓存 | ~/.local/share/eden/shader/
崩溃转储 | ~/.local/share/eden/crash_dumps/
桌面图标 | ~/.local/share/applications/eden-emulator.desktop
游戏库 | ~/.local/share/eden/ 下游戏目录（Echoes of Wisdom XCI 5.8G 在 game dirs 里）


<!--EndFragment-->
</body>
</html>