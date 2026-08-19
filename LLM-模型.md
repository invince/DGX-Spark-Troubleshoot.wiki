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


<!--EndFragment-->
</body>
</html>

- 之前比较成熟的是使用 aeon-7的 qwen3.6 nvfp4, 配合aeon的 aeon-vllm-ultimate vllm镜像启动。配合了dflash模型做推测，效果比mtp好。
- 但是这里有个坑， qwen3.6 35b a3b开启dflash，会经常进入死循环，而且指令执行能力不行，反复强调别打印用户名密码，就是做不到。27b+dflash或者单开35b a3b用下来没问题。 27b+dflash用下来是最好的。
- 目前在试各类qwen 3.8 27b nvfp4. 但是目前mtp没成功， dflash效果也不好（因为我还没找到qwen 3.8版训练的dflash)
- qwen3.8是真强，就是慢，我平常hermes接入deepseek v4 flash, 黑神话悟空的坑卡了很久，qwen3.8看了之前的doc一下就解决了，deepseek已经断言不行了。
- 截至2026/08/19  根因：MTP 头结构与 vLLM 的 Qwen3_5MTP 实现不匹配，加载时断言崩溃。

具体：Qwen3.8-27B 所有变体（AEON-7 官方 BF16、JonathanColetti、joshebbs、sakamakismile、hwkranger、aday777）的 MTP 头 q_proj 都是 48 heads [12288, 5120]，而 vLLM（AEON 0.26.0 和官方 0.27.1 都实测过）的 Qwen3_5MTP 按 config 里的 24 heads 构建 fused qkv → load_merged_column_weight 断言必崩。

上游还没修，0.28+ 也没发布。sakamakismile 卡上声称"0.27.1 MTP 跑通"在本机不可复现——所以现在 Qwen3.8 只能裸跑（~11-12.6 tok/s），或者等 z-lab 官方 Qwen3.8-27B-DFlash drafter 发布（目前 z-lab 最新还停在 3.6 系）。
