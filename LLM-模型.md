# 模型引擎
- 目前使用vllm, 因为支持nvfp4，还没尝试tensorRt
- 以前部署过llama.cpp

# 安装
- 图省事，之前在b站上看到个工具 https://github.com/0111/dgxspark-manager， 然后找hermes装了一下，默认集成vllm, litellm, openwebui, searchxng
- 应该还有类似的项目
- 但是目前vllm我替换成自己运行的docker compose了

# 模型
<html>
<body>
<!--StartFragment-->

Qwen3.6-35B-A3B + DFlash + 128k context x8并行 | 44-53（稳定后实测 44.2/45.0/49.3/53.0；官方 README 水分更高 75-123，按任务类型）
-- | --
Qwen3.6-27B XS + DFlash + 128k context x8并行 | 24-32 英文 / ~16 中文
Qwen3.8-27B modelopt 无投机 + 128k context x4并行 | ~11-12.6（短/长任务一致稳定）
**Qwen3.8-27B unsloth NVFP4 + DSpark(k=7) + 128k context x4并行（2026-08-20 起生产）** | **英文 fresh 12.3 / 中文 fresh ~7.6 / 长前缀续写 52 / 思考 29.9 / 首token 0.54s**


<!--EndFragment-->
</body>
</html>

- 之前比较成熟的是使用 aeon-7的 qwen3.6 nvfp4, 配合aeon的 aeon-vllm-ultimate vllm镜像启动。配合了dflash模型做推测，效果比mtp好。
- 但是这里有个坑， qwen3.6 35b a3b开启dflash，会经常进入死循环，而且指令执行能力不行，反复强调别打印用户名密码，就是做不到。27b+dflash或者单开35b a3b用下来没问题。 27b+dflash用下来是最好的。
- qwen 3.8 27b 方案已定（2026-08-20）: **unsloth/Qwen3.8-27B-NVFP4 + Doopeworld/Qwen3.8-27B-DSpark-vLLM drafter(k=7)**，官方 vllm-openai:v0.27.1-aarch64 镜像。MTP 和 DFlash 之前都踩坑（原因见下），DSpark 是最终解
- qwen3.8是真强，就是慢，我平常hermes接入deepseek v4 flash, 黑神话悟空的坑卡了很久，qwen3.8看了之前的doc一下就解决了，deepseek已经断言不行了。
- 截至2026/08/19  根因：MTP 头结构与 vLLM 的 Qwen3_5MTP 实现不匹配，加载时断言崩溃。

具体：Qwen3.8-27B 所有变体（AEON-7 官方 BF16、JonathanColetti、joshebbs、sakamakismile、hwkranger、aday777）的 MTP 头 q_proj 都是 48 heads [12288, 5120]，而 vLLM（AEON 0.26.0 和官方 0.27.1 都实测过）的 Qwen3_5MTP 按 config 里的 24 heads 构建 fused qkv → load_merged_column_weight 断言必崩。

补充（2026-08-20）:
- unsloth 的 MTP 头同样是 48 heads [12288, 5120]（抓 model_mtp.safetensors header 证实），vLLM ≤0.27.1 必崩；**0.27.2rc1+ 已修**（NVFP4+MTP 实测 22 t/s 单流），但 MTP 在 16K ctx + 2 并发格子**两次整机硬重启**（GPU/SoC lockup）→ 只适合短上下文，agent 长负载勿用
- DFlash：z-lab 官方 Qwen3.8-27B-DFlash 至今未发布（z-lab 最新还是 3.6 系）；社区 kstoyanov99/Qwen3.8-27B-Dflash（同代 5层/32heads/SWA-2048）实测长任务接受率崩到 6.1%（11 t/s 比裸跑慢）；跨代 3.6 drafter 同样崩（3-12%）
- **最终方案 = DSpark**：Doopeworld/Qwen3.8-27B-DSpark-vLLM drafter（vocab 248320 匹配主模型，block_size 7，2.6GB）+ vLLM 0.27.1 自带 dspark method（AEON 0.26.0 没有，需官方镜像）。实测：英文 fresh 12.3 / 长前缀续写 52 / 思考 29.9 t/s，无硬重启问题
- ⚠️ **uncensored 微调版（joshebbs 等）+ 原版 DSpark drafter = 接受率崩**（实测 fresh 5 t/s 比裸跑慢，温度 0 也一样）——drafter 必须匹配主模型分布；DSpark 生态目前没有 uncensored 变体，要 uncensored 只能走 GGUF+MTP（llama.cpp/Ollama）路线
- 坑：unsloth NVFP4 自带 FP8 KV cache（KV 容量 ×2），配 `--attention-backend flash_attn` 会启动失败，需去掉让 vLLM 自动选 triton_attn；官方 vllm-openai 镜像 ENTRYPOINT 是 ["vllm","serve"]，compose 里不能写 entrypoint: vllm（那是 AEON 镜像的写法）
