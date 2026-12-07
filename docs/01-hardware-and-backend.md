# 硬件与推理后端

## 1. 为什么是 Vulkan，不是 ROCm

- Windows 上 ROCm 支持面窄，安装与版本耦合重；Vulkan 后端在 llama.cpp 里成熟、可移植。
- 在 RX 9070 XT 上，Vulkan 的生成速度高于同机 ROCm 路径，且不需要改驱动/BIOS。
- 代价：少了部分 ROCm 专属优化；但流水线是批处理，稳定比峰值更重要。

## 2. 常驻组合

| 端口 | 模型 | 量化 | 上下文 | 槽位 | 用途 |
|---|---|---|---|---|---|
| 8080 | Ternary-Bonsai 4B | Q2_0 | 128K | 1 | L1 逐篇抽取 / C 层分类 |
| 8081 | Ternary-Bonsai 9B | Q2_0 | 128K | 1 | 复核、L3 起草 |
| 8082 | Qwen3-0.6B | Q8_0 | 16K | 2 | CPU 兜底、极低优先级分诊 |
| — | Ternary-Bonsai 27B | Q2_0 | 64K，KV iq4 | 1 | 终审，时间切片独占 |

4B 单槽是关键决策：8 槽×24K 时 4B 占 6.1GB，9B decode 掉到 74 t/s；改成 1 槽×128K 后 4B 只占 2.8GB，9B 恢复到 104.6 t/s，4B 自身 prefill/decode 不变。批处理场景下单槽吞吐足够，省下的显存留给 9B。

## 3. 27B 的边界

- 27B Q2_0 + 64K + KV iq4 约占 12.4GB。
- 与 4B 同时驻留时，专用显存 14.36GB + 共享 4.17GB，27B 掉到 4.3 t/s，4B prefill 掉到 248–316 t/s。
- 结论：**16GB 上不可共存**。终审时停掉 4B/9B，跑完再恢复。

## 4. Windows 上的工程坑

### 4.1 Job Object 连带回收

从控制台或某些 Agent Shell 里 `Start-Process` 的子进程，会在父进程退出时被 Job Object 一起杀掉。表现是“模型刚监听就消失”。

解决：用 WMI `Win32_Process.Create` 创建进程，脱离调用方 Job Object；或用 `pythonw` + 独立启动器。

### 4.2 后台进程优先级

CPU 上的 0.6B 用 `--threads 8`、`ProcessorAffinity=0xFF`、`BelowNormal`，避免和前台/GPU 服务抢核。

### 4.3 内存守卫

下载/解析前检查可用内存；阈值设太高会导致每轮空等。实测 512MB 阈值足够，1500MB 会让 1.3GB 空闲的机器每篇卡 10 分钟。

### 4.4 指标不可信

llama-server 的 `requests_processing` 可能显示 0，但 `/slots` 里 `is_processing=true`、`n_prompt_tokens_processed < n_prompt_tokens` 说明在 prefill。调度必须以 `/slots` 为准。

### 4.5 上下文溢出

4B 的 12K 工作上下文遇到 14–16K 的长 prompt 会直接 400。解决：按 token 预算截断，而不是按字符数猜；或把单篇输入控制在 8K–10K token。

### 4.6 思考模式

Qwen3 系列默认可能只输出 thinking，`max_tokens` 被吃光后 `content` 为空。分类/抽取任务用 `chat_template_kwargs: {"enable_thinking": false}`（llama.cpp 支持时），或 `/no_think` 软开关。实测 4B 关闭思考后单篇分类 0.4–0.6 秒。

## 5. 启动参数建议

```bash
llama-server \
  -m model.gguf \
  -ngl 99 \
  --ctx-size 131072 \
  --parallel 1 \
  --host 127.0.0.1 --port 8080 \
  --metrics --no-webui
```

- 4B/9B 常驻；27B 用 `--ctx-size 65536`、KV `iq4_nl`，单独启动。
- 不在 16GB 上同时起两个大模型服务；不做 CPU 跑大模型。
