# 16GB 单卡本地论文流水线（Windows + AMD Vulkan）

在**一张 16GB AMD 显卡、Windows 11、不装 ROCm** 的条件下，用 llama.cpp Vulkan 和一组小模型，搭一条可追溯的论文检索、下载、抽取与综合流水线。

这不是排行榜复现，而是一份**约束优先**的工程记录：先按显存和系统过滤，再谈模型质量；先保证引用可回源，再谈总结。

## 硬件与后端

| 项 | 配置 |
|---|---|
| GPU | Radeon RX 9070 XT 16GB |
| 系统 | Windows 11 |
| 后端 | llama.cpp b13019，Vulkan |
| 常驻模型 | Ternary-Bonsai 4B / 9B（Q2_0），Qwen3-0.6B Q8（CPU） |
| 终审模型 | Ternary-Bonsai 27B Q2_0，64K，KV iq4，时间切片独占 |

## 实测摘要（2026-12-07）

| 模型 | 场景 | 速度 | 显存 |
|---|---|---|---|
| Bonsai 4B Q2_0 | 单发 1×128K | prefill 5,806 t/s / decode 148–154 t/s | 约 2.8GB |
| Bonsai 9B Q2_0 | 128K 常驻 | decode 104.6 t/s | 与 4B 合计约 10.6GB |
| Bonsai 27B Q2_0 | 64K / KV iq4 | 短请求 48.5 t/s；8K 24.3 t/s；prefill 1,150 t/s | 约 12.4GB，不能与 4B 共存 |
| Qwen3-0.6B Q8 | CPU 8 线程 | 关闭思考后约 0.5–3 秒/篇 | 内存约 1GB |

结论：**4B + 9B 可以常驻共存；27B 只能独占时间切片。** 排行榜头部与 16GB 可跑集合几乎不重叠，选型必须先做显存过滤。

## 流水线

```
harvest（OpenAlex/PubMed/Crossref/arXiv/ERIC）
  → dedupe（DOI 或标题+年份+期刊完全相同）
  → fetch（OA PDF，curl_cffi + 落地页解析 + OA 兜底）
  → parse（页级文本块）
  → L1（逐篇结构化抽取，引文回源）
  → L1.5（定量学习过程抽取）
  → L2（TF-IDF + KMeans 聚类压缩）
  → L3（9B 起草 / 27B 终审）
```

分层：A 核心全文 + 严格校验；B 支撑 9B 为主；C 背景只做元数据，4B/0.6B 处理。低置信度拒评，不把单篇、单量表或单一信号写成结论。

## 文档

- [硬件与推理后端](docs/01-hardware-and-backend.md)
- [模型选型复盘](docs/02-model-selection.md)
- [流水线与分层](docs/03-pipeline.md)
- [实测数据](docs/04-benchmarks.md)
- [下载与检索策略](docs/05-download-and-retrieval.md)
- [示例配置](configs/example.toml)

## 边界

- 仓库只含方法、配置模板和实测数据，**不含论文全文、个人数据、API key**。
- 示例路径均为占位符；数值来自单台机器，换硬件需重测。
- 不绕过付费墙或登录；只下载 OA 全文，付费论文保留元数据与摘要。

## License

MIT
