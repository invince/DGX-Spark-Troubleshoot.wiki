# 模型引擎
- **2026-09-15 起：SGLang 为主力引擎** —— 校准 NVFP4 draft + 262144 原生上下文；vLLM 退为备用（两者互斥，同一块 128GB 统一内存只能跑一个）。选型依据见 [[LLM-引擎实测-vLLM-vs-SGLang]]，部署与排坑见 [[LLM-SGLang-部署]]
- 历史：vLLM（先支持了 nvfp4）、更早 llama.cpp；TensorRT 未尝试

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

## 2026-09-15：引擎换代（vLLM → SGLang）

**新生产配置**：`edp1096/Huihui-RadixArk-Qwen3.8-27B-abliterated-NVFP4`（modelopt NVFP4, rev `21565d3`）
+ `maurienne-ai/Qwen3.8-27B-DFlash2-NVFP4-RTNcal`（**校准 NVFP4** draft，1.55 GB，`DFLASH` 16 draft tokens）
+ `mem-fraction-static 0.50`、262144 原生上下文、KV cache auto（checkpoint 自带 FP8 标定）。
端口 `:30000` 直连 / `:30001` keepalive 代理（**agent 走代理**）。

**为什么换**：上游那份 "SGLang + 校准 NVFP4 + D16" 配方在 vLLM 上搬不过来 ——
① 校准 NVFP4 draft 在 vLLM 0.28 的 dflash 路径**加载直接失败**
（`mat1 and mat2 shapes cannot be multiplied (8192x5120 and 2560x10240)`，该 checkpoint 是给 SGLang 的打包）；
② 把 depth 提到 16 在原 bf16 draft 上**反而更差**（draft 训练 block 是 8，出分布）。

**换了以后的实际收益**（同一把冻结 battery，各跑两遍）：

| 负载 | vLLM（旧） | SGLang（新） |
|---|---|---|
| code (EN) | 45.8 / 45.2 | **57.0 / 49.3** |
| reasoning (FR) | 48.5 / 47.9 | **63.7 / 57.0** |
| technical explain (FR) | **36.0 / 35.6** | 32.0 / 28.8 |
| free prose EN/FR/DE | **21.6 / 20.4 / 23.5** | 20.3 / 19.4 / 17.4 |
| **agent 环（8 轮/8K 前缀）** | 54.0 ms/tok, TTFT 1.2s | **43.9 ms/tok, TTFT 0.27s** |

⇒ **代码/推理/agent 明显更强，散文与多语言（尤其德语）变差。**（完整数据与失败实验：[[LLM-引擎实测-vLLM-vs-SGLang]]）

**配套改动**（详情见 [[LLM-SGLang-部署]]）：
- 部署形态改为 **DGX Model Manager 的 Compose 部署** `dmm-sglang-qwen38`（面板可启停，`restart: unless-stopped` = 开机自启）
- vLLM 容器**保留但停用**；`dgxspark-model-loader.service`（开机自拉 vLLM）已 disable
- LiteLLM `qwen` / `qwen-fast` / `qwen-sglang-direct` → SGLang；`qwen-vllm*` 保留给备用栈
- Hermes 两个 profile + asurada 的 qwen 都指向 LiteLLM :4000（换端点后要**全局扫兄弟机**，
  asurada 曾留着退役端口）
- ⚠️ **SGLang 与 ComfyUI 互斥**：ComfyUI 占 30-70 GB 统一内存会让 SGLang 静默退出（`ExitCode=0` + 重启循环）

