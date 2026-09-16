# LLM SGLang 部署与排坑

2026-09-15 起 **SGLang 成为主力引擎**（vLLM 退为备用）。本页记录它怎么起来的、怎么切、以及踩到过什么。

> 相关页面：[[LLM-模型]]（历史方案脉络）· [[LLM-引擎实测-vLLM-vs-SGLang]]（实测数据与选型依据）

## 当前形态

```
Compose 部署（由 DGX Model Manager 托管）
  compose 文件  ~/.local/share/dgx-model-manager-v2/compose/stacks/sglang/sglang-qwen38/compose.yaml
  元数据        …/deployment.json          (managed_by: docker-compose)
  项目名        dmm-sglang-qwen38
  容器          dmm-sglang-qwen38-inference-1   (引擎, :30000, GPU)
                dmm-sglang-qwen38-keepalive-1   (keepalive 代理, :30001)
  重启策略      restart: unless-stopped  →  docker daemon 开机自动拉起（= 开机自启）
```

容器内**实际生效**的参数（从运行中容器的 server_args 读出，不信配置文件）：

| 项 | 值 |
|---|---|
| 目标模型 | `edp1096/Huihui-RadixArk-Qwen3.8-27B-abliterated-NVFP4` @ `21565d389…` |
| 投机 | `DFLASH`, draft `maurienne-ai/Qwen3.8-27B-DFlash2-NVFP4-RTNcal` @ `bd7a934…`, `modelopt_fp4`, **16** draft tokens |
| 上下文 | `context_len=262144` |
| KV pool | `max_total_num_tokens=175058`（本次 boot） |
| 其它 | `mem_fraction_static=0.50` / chunked prefill 8192 / `disable_flashinfer_autotune` / torch-compile / radix prefix cache / `max_running_requests=8` / sleep-on-idle / `reasoning_parser=qwen3` / `tool_call_parser=qwen3_coder` |

## 为什么用 Model Manager 的 Compose（而不是 systemd）

Model Manager v2 用**文件系统**描述部署：`compose/stacks/<engine>/<slug>/{deployment.json,compose.yaml}`
（`<engine>` 必须是 `engine_catalog.yaml` 里的 key —— `sglang` ✓）。它的动作就是
`docker compose -f compose.yaml up -d --remove-orphans` / `down` / `ps --format json` / `config -q`。

好处：面板能启停/看日志、`restart: unless-stopped` 就是开机自启、配置有快照可回退。
照抄管理器自己生成 stack 的约定（`name: dmm-<slug>`、`io.dgx-model-manager.*` labels）面板才认得。

### 实现细节（踩过）

**① 不要用 `network_mode: host`**（与 `ports:` 互斥）—— 用默认 bridge + 发布端口：
引擎 `0.0.0.0:30000:30000`；代理作为第二个 service `0.0.0.0:30001:30001`，
`UPSTREAM=http://inference:30000`（**服务名**，不是 127.0.0.1）。代理复用同一个 SGLang 镜像跑
（`python3 /out/keepalive-proxy.py 30001`，纯标准库），不额外拉镜像。

### 为什么必须有 keepalive 代理 ✅/❌

❌ **直连 :30000 给 agent 客户端** —— SGLang 会把 tool-call 的参数缓冲到流末尾再发
（上游实测写 400 行文件时静默 **127 秒**），客户端会掐掉流。
✅ **agent 走 :30001** —— 代理只在 SSE 事件边界注入 keepalive，不改内容。:30000 留给 curl / benchmark。

## LiteLLM 接线（:4000）

LiteLLM 在 docker 里（network `dgxspark-manager_default`），SGLang 端口发布在宿主上，
**从 LiteLLM 容器里要用桥接网关地址 `172.18.0.1`，不是 127.0.0.1**。

| LiteLLM 模型名 | 后端 | 用途 |
|---|---|---|
| `qwen` | `http://172.18.0.1:30001/v1` | 默认，agent 走代理 |
| `qwen-fast` | 同上 + `chat_template_kwargs.enable_thinking=false` | 关思考，简单/批量 |
| `qwen-sglang-direct` | `http://172.18.0.1:30000/v1` | 绕代理，bench/curl |
| `qwen-vllm` / `qwen-vllm-fast` | 已停用的 vLLM :8000 | 备用栈的名字保留 |

改动落点（缺一个就不生效）：

1. `~/.config/dgx-model-manager-v2/config.json` 的 `services.sglang_base` → `http://127.0.0.1:30000`（面板状态探测）
2. 让 litellm 容器拿到本地模型服务的 API key —— **只写进 `.env` 不够**，必须注入容器的 `environment:`，
   因为 `litellm.yaml` 读的是容器环境变量（密钥本身不入库、不进文档）
3. `config/litellm.yaml` 加上表里的模型条目
4. `docker compose up -d litellm`（改 env 必须**重建容器**，restart 不生效）

## 日常操作

```bash
# 启停（面板 Deployments → sglang-qwen38 等价）
docker compose -f ~/.local/share/dgx-model-manager-v2/compose/stacks/sglang/sglang-qwen38/compose.yaml up -d
docker compose -f ~/.local/share/dgx-model-manager-v2/compose/stacks/sglang/sglang-qwen38/compose.yaml down

# 切到备用 vLLM（两个引擎互斥，先停 SGLang）
docker compose -f ~/.local/share/dgx-model-manager-v2/compose/stacks/vllm/vllm-qwen/compose.yaml up -d

# 就绪判定（boot ≈ 7-9 分钟；容器 Up ≠ 模型就绪）
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:30000/health   # 期望 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:30001/health   # 引擎没好时 503
```

**两个引擎互斥**：vLLM 0.33 + SGLang 0.50 在同一块 128 GB 统一内存里放不下。

## 坑 1：崩溃循环 —— ExitCode=0 + RestartCount 攀升（真凶是 ComfyUI）

**症状**：容器反复重启。`docker inspect` 显示 `RestartCount` 一路涨、`ExitCode=0`、`OOMKilled=false`，
`docker logs` **没有任何报错**（只有 torch.compile 的 warning），卡在 `Multi-thread loading shards`。
看起来极像上游说的"GB10 上 SGLang 静默 SystemExit"。

**真因**：**有东西在抢统一内存 —— 这次是 ComfyUI**（被桌面 session 重新拉起、空闲，占 29.4 GB + 显存）。
SGLang 按 mem-fraction 0.50 申请不到就**优雅退出（所以退出码是 0）**，`unless-stopped` 再拉起来，循环。

诊断顺序：

```bash
ps -eo pid,etimes,rss,args --sort=-rss | head -5      # 找出 RSS 最大的 python3
free -g | sed -n 2p                                   # available 掉到多少
sudo dmesg -T | grep -iE "nvm|oom" | tail             # 通常什么都没（不是内核杀的）
curl -s http://127.0.0.1:8188/queue                   # ComfyUI 队列：空也可能占着内存
```

证据对比：ComfyUI 在跑时 `available≈33-44 GB` → 启动失败；杀掉后 `available≈69 GB` → 启动成功（`RestartCount=0`）。

```bash
# 关 ComfyUI（队列空时无损失）
pkill -f "comfyu[i]/venv/bin/python3"
# 恢复 ComfyUI（先停 SGLang）
/ai/tools/comfyui/venv/bin/python3 /ai/tools/comfyui/main.py --listen --port 8188 --vram-headroom 8 --enable-manager
```

⚠️ 上游 `run.sh` 有「GPU 忙就拒启动」的闸，**compose 路线没有这道闸** —— 它不会拒绝，只会崩了又重启。
所以起 SGLang 前务必确认 ComfyUI 关着：`pgrep -af "comfyu[i]/main.py"`。
（系统里那个 `comfyui.service` 是 inactive 的；实际跑的是桌面 session 拉起的进程。）

## 坑 2：KV pool 是"启动彩票"

同一份配置，不同次 boot 拿到的池子不一样（本机实测 `261347` 与 `175058`）。池子按**启动那一刻宿主空闲内存**算：
刚杀完进程就起（页缓存还占着）→ 池子小；等页缓存回落或开机后最先起 → 池子大。

注意 175058 **小于** 262144 的窗口。日常够用，但要灌 200K+ 整段长上下文时值得先 `down && up` 拿个大池子。
（上游另提到：比池子还大的 prompt 直连引擎会被排队并卡住后续请求 —— 长 prompt 走代理端口。）

## 坑 3：sudo 预检挡住上游安装器

上游 `install.sh` 第 8 步用 `sudo -n true` 做预检（非交互），在 Hermes 终端里**一定过不去**：
工具的密码注入只在 sudo 真的弹提示时发生，`sudo -n` 不弹；同一命令链里先跑 `sudo -v` 也无效。
而普通 `sudo <cmd>` 是可用的。

⇒ 走 `--no-service`（不需要 sudo，`./run.sh` 前台起），或**自己写 unit / 用 model manager 的 compose**（本机最终选择）。

## 历史形态（已停用，保留备查）

最初是 systemd：`/etc/systemd/system/qwen38-sglang.service`（`docker run --network host --rm`，`Restart=always`）
+ `qwen38-keepalive.service`（`UPSTREAM=http://127.0.0.1:30000`，:30001）。
改成 compose 后已 `stop` + `disable`（**文件保留未删**，快照见主仓库 `systemd/`）。

⚠️ 同时**必须关掉 vLLM 的开机自拉**：`dgxspark-model-loader.service`（enabled）开机跑
`~/workspace/dgxspark-auto-load-model.sh`（内容是 `docker start dgxspark-manager-vllm`）。
不 disable 的话每次开机 vLLM 会抢 GPU/统一内存。已 `systemctl disable`（可逆）。
