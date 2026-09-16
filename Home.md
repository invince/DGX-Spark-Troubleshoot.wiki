# DGX-Spark-Troubleshoot

DGX Spark (GB10 / ARM64) 部署与排障经验库。

## 页面导航

### LLM 推理
- [[LLM-模型]] — 模型/引擎方案脉络（vLLM → SGLang 的来龙去脉）、投机解码（MTP/DFlash/DSpark）踩坑
- [[LLM-引擎实测-vLLM-vs-SGLang]] — **2026-09-15 实测对比**（冻结 battery + agent 环）、失败实验、仪器陷阱
- [[LLM-SGLang-部署]] — SGLang 的 Compose 部署、LiteLLM 接线、切换/回滚、崩溃循环排障

### 游戏 / 模拟器
- [[Game-Epic]] — Epic 游戏 / 黑神话 (Proton ARM64)
- [[Game-Steam]] — Steam ARM64 客户端
- [[Game-Eden-switch-emulator]] — Eden Switch 模拟器

### 系统
- [[Android-emulator]] — Waydroid Android 模拟器（X11 + Weston 嵌套）
- [[Win11-Arm-VM]] — Windows 11 ARM64 VM (QEMU/KVM)

## 最近更新

- **2026-09-15** — 主力引擎换到 SGLang（校准 NVFP4 draft + 262144 上下文），实测：code +17%、reasoning +25%、
  agent 环 TTFT 低 4.4 倍；散文/德语 −9~−30%。详见 [[LLM-引擎实测-vLLM-vs-SGLang]] 与 [[LLM-SGLang-部署]]

## 使用说明

- 所有记录均为本机 (DGX Spark, Ubuntu 24.04) 实测
- 带 ✅ 标记 = 已验证跑通；❌ 标记 = 已排除/推翻的方案
- **页面名不要用 `[` `]`** —— wiki 链接语法是 `[[页面名]]`，页面名里含 `]` 会让解析器在第一个 `]` 处断句，
  链接会被解析成 `class="internal absent"`（失效）。同理避免 `|`（它被用作 `[[页面|显示文本]]` 的分隔符）
- 数据与脚本的原始归档在主仓库 [DGX-Spark-Troubleshoot](https://github.com/invince/DGX-Spark-Troubleshoot)
  （`docs/` 有同源文档、`benchmarks/2026-09-15/` 有原始测量输出、`scripts/` 有复现脚本）
