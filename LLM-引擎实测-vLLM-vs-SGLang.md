# LLM 引擎实测：vLLM vs SGLang（Qwen3.8-27B NVFP4）

实测日期 **2026-09-15**，机器：DGX Spark / GB10，128 GB 统一内存。
两个引擎**各自独占整机**（ComfyUI 关闭），客户端侧测量，**同一把仪器**。

> 相关页面：[[LLM-模型]]（历史方案脉络）· [[LLM-SGLang-部署]]（部署与排坑）

## ✅ 结论先行

| 负载形状 | 更快的引擎 | 差距 |
|---|---|---|
| 结构化：代码 / 推理 / 工具调用 | **SGLang** | code +17%、reasoning +25% |
| 散文 / 多语言（尤其中德文） | **vLLM** | prose −9 ~ −30% |
| 混合平均（8 项取平均） | 基本打平 | SGLang +2.3% |
| **agent 环（重发长前缀 + 短回答）** | **SGLang** | 每 token +18.7%，**TTFT 低 4.4 倍** |

一句话：**SGLang 的优势全在"可预测的结构化输出"上**（块式 drafter 的收益区），散文区反而退步。
选引擎按工作负载，不是越快越好。

## 仪器：不要用自造探测器

用上游 `hasso5703/dgx-spark-qwen38` 的**冻结 battery**（`bench-matrix.sh`, battery v1）：
8 探针 × EN/DE/FR、greedy、**两次调用 delta**（同 prompt 发 80 与 680 max_tokens，用耗时差/token 差算斜率，
自动抵消 prefill/TTFT）、样本不可靠时**拒发数字**。

自造探测器的坑（本次实测踩过）：把 SSE chunk 当 token、漏掉 `reasoning_content` 字段、TTFT 没扣干净
—— 同一个服务能给出 34 与 45.8 tok/s 两种"结果"。

协议：model load 后**丢弃第一个 batch**（实测首轮 23.8 tok/s vs 之后 40+）。
本机噪声底：同配置完整重载后重跑，**vLLM ±1.0~1.7%**、**SGLang 10~14%**（所以 SGLang 单次数字不可当精确值）。

⚠️ 上游 README 标题的「65 tok/s」来自它自研的 `bench.sh`；换成这把可比的 battery，同一配置只有
code 40/34、math 49.5、prose 22/20/18。**看到任何 tok/s 先问是哪把尺子。**

## 两套被比较的配置

| | vLLM 栈（备用） | SGLang 栈（主力） |
|---|---|---|
| 目标模型 | `huihui-qwen38-abliterated-nvfp4`（compressed-tensors NVFP4） | `edp1096/Huihui-RadixArk-Qwen3.8-27B-abliterated-NVFP4`（modelopt NVFP4, rev `21565d3`） |
| 投机 draft | `qwen38-dflash2-drafter`（**bf16** DFlash2, 3.85 GB） | `maurienne-ai/Qwen3.8-27B-DFlash2-NVFP4-RTNcal`（**校准 NVFP4**, 1.55 GB） |
| draft depth | **8** | **16** |
| KV cache | fp8 | auto（checkpoint 自带 FP8 KV 标定） |
| 上下文 | 131072 | **262144** 原生 |
| mem fraction | 0.33 | 0.50 |
| 其它 | async scheduling / chunked prefill / prefix caching / max-num-seqs 4 | flashinfer / chunked prefill 8192 / torch-compile / radix prefix cache / max-running-requests 8 |

## 冻结 battery 结果（tok/s，各两次独立运行）

| probe | vLLM (bf16 d8) | SGLang (NVFP4 d16) | SGLang 变化 |
|---|---|---|---|
| code (EN) | 45.8 / 45.2 | **57.0 / 49.3** | **+16.8%** |
| reasoning (FR) | 48.5 / 47.9 | **63.7 / 57.0** | **+25.2%** |
| code (DE) | 40.1 / 39.4 | 43.3 / 40.5 | +5.4% |
| technical explain (FR) | **36.0 / 35.6** | 32.0 / 28.8 | −15.1% |
| free prose (EN) | **21.6 / 21.3** | 20.3 / 18.1 | −10.5% |
| free prose (FR) | **20.4 / 20.2** | 19.4 / 17.6 | −8.9% |
| free prose (DE) | **23.5 / 23.1** | 17.4 / 15.2 | **−30.0%** |
| math (EN) | 50.1 / 49.5 | 仪器两次拒发 | n/a |

汇总：结构化（code/reasoning/tech）**42.3 → 46.4（+9.8%）**；散文（prose 三语）**21.7 → 18.0（−17.0%）**；
8 项平均 **33.5 → 34.3（+2.3%）**。

### math 为什么量不出来

两次都是 `Δtok=59, Δt=0.40-0.51s` → 判为不可靠样本（答案太短，两调 delta 量不出斜率）。
原因**不是速度**：这套 SGLang 栈的 patched chat template 默认 `reasoning effort = lean`，数学题答得太短。
vLLM 那边模板没这个设置，所以能测到 50。想测数学先把模板 effort 调高。

## agent 环（这一项才对应 agent 体验）

单轮 tok/s 不能代表 agent 体感：agent 每一轮**重发整段对话**再要一个短回答，
决定体感的是 **prefix 能否复用** 与 **TTFT**。用上游 `bench-agent.py`（8 轮 × ~6.5-7.4K 前缀，每轮 130 token）：

| | vLLM (bf16 d8) | SGLang (NVFP4 d16) |
|---|---|---|
| 环中位 ms/tok | 54.0 | **43.9**（快 18.7%） |
| 有效吞吐 | 18.5 tok/s | **22.8 tok/s** |
| 环内 TTFT | 1.08-1.62 s | **0.25-0.28 s**（低 4.4 倍） |
| 冷启动那一轮 | 84.9 ms/tok | **70.6 ms/tok** |
| prefix cache | 每加 1K prompt +0 ms（正常复用） | 同样 +0 ms |

两个引擎的 prefix cache 都在工作 —— 上游提到的「vLLM 配 drafter 时会丢一个可缓存块」的问题**在我们这套上没出现**。
即便如此 SGLang 仍然在 agent 形状上双赢。**TTFT 才是体感关键**：agent 每轮都要等第一次输出，8 轮就是 8 次。

## ❌ 失败实验（同样有价值）

### 1. bf16 draft 上把 depth 提到 16 → 更差

同一台机、同一 draft，只改 `num_speculative_tokens` 8 → 16：

| probe | bf16 d8 | bf16 d16 | 变化 |
|---|---|---|---|
| math (EN) | 50.1 | 54.5 | +8.8% |
| code (EN) | 45.8 | 40.3 | **−12.0%** |
| code (DE) | 40.1 | 40.9 | +2.0% |
| technical (FR) | 36.0 | 30.5 | **−15.3%** |
| reasoning (FR) | 48.5 | 40.0 | **−17.5%** |
| prose EN/FR/DE | 21.6/20.4/23.5 | 19.8/18.2/18.9 | −8 ~ −20% |

远超噪声底（±1.7%）→ 真实劣化。原因：该 draft 的 `config.json → dflash_config.block_size` 就是 **8**，
强迫它一次 draft 16 个 token 属于出分布。
⇒ **draft depth 必须与 draft 的训练 block 配套，别人的 depth 数字不能单独搬。**

### 2. 校准 NVFP4 draft 在 vLLM 上加载失败

`maurienne-ai/Qwen3.8-27B-DFlash2-NVFP4-RTNcal`（1.55 GB，比 bf16 draft 小 2.3 GB，正是它的卖点）
在 vLLM 0.28 的 dflash 路径上：

```
(EngineCore) WARNING [modelopt.py:1011] Detected ModelOpt NVFP4 checkpoint (quant_algo=NVFP4)
(EngineCore) ERROR   [core.py:1346] RuntimeError: mat1 and mat2 shapes cannot be multiplied (8192x5120 and 2560x10240)
```

vLLM 认得出是 ModelOpt NVFP4，但 dflash draft 的量化线性层对不上打包格式 —— 该 checkpoint 的
`library_name`/tags 就是 **sglang**。⇒ **vLLM 吃不到它的升级（校准 NVFP4 draft + D16），要吃得换 SGLang。**

vLLM 侧相关旋钮（查过源码）：`use_heterogeneous_vocab`（缩减 draft 词表，上游 flash lane 上值 +20-25%）
**要求 `method='draft_model'`，不含 dflash**；`dspark_draft_topk` 是 DSpark 专用。

## 复现

```bash
git clone --depth 1 https://github.com/hasso5703/dgx-spark-qwen38 /tmp/dgx-spark-qwen38
# 下面用 $SGLANG_API_KEY 代指本地服务的 API key（从本机凭据来源取，别写进文档）

# vLLM（:8000，备用栈起来后；该栈无鉴权）
cd /tmp && LABEL=vllm BASE_URL=http://127.0.0.1:8000 MODEL=qwen API_KEY= \
  bash /tmp/dgx-spark-qwen38/bench-matrix.sh

# SGLang（:30000 直连，绕开代理）
cd /tmp && LABEL=sglang BASE_URL=http://127.0.0.1:30000 MODEL=qwen3.8-27b \
  API_KEY="$SGLANG_API_KEY" bash /tmp/dgx-spark-qwen38/bench-matrix.sh

# agent 环（走 :30001 代理才是 agent 真实路径；key 按上游 bench-agent.py 说明从环境变量传入）
python3 /tmp/dgx-spark-qwen38/bench-agent.py --port 30001
```

> 测量产物**不要放 /tmp**（本机实测被系统清理过一次）：落 `~/workspace/benchmarks/<日期>/`。
> 主仓库里还有三个复现脚本：`scripts/run_variant.sh`（改 compose→重载→跑 battery 的 A/B 驱动）、
> `scripts/agent_ab.sh`（两引擎轮流测 agent 环并自动切回）、`scripts/verify_litellm.py`（五个入口端到端验证）。
