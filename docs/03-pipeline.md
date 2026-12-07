# 流水线与分层

## 1. 阶段

```
harvest → ingest → dedupe → oa → fetch → parse → L1 → L1.5 → L2 → L3
```

| 阶段 | 做什么 | 产物 |
|---|---|---|
| harvest | OpenAlex/PubMed/Crossref/arXiv/ERIC 检索 | 题录 |
| ingest | 规范化、入库、来源去重 | `papers` |
| dedupe | DOI 或标题+年份+期刊完全相同 | `canonical_id` |
| oa | 补 OA 链接（OpenAlex best_oa_location 等） | `oa_url` |
| fetch | 下载 OA PDF，落地页解析，OA 兜底 | `downloads`、PDF |
| parse | 页级文本块 | `documents`、chunks |
| L1 | 逐篇结构化抽取 | `analyses`、`quotes` |
| L1.5 | 定量学习过程抽取 | 定量表 |
| L2 | 聚类压缩 | 主题簇 |
| L3 | 起草 + 终审 | 综合报告 |

## 2. 数据模型（SQLite）

- `papers`：题录、DOI、摘要、`oa_url`、`pdf_path`、`canonical_id`。
- `downloads`：`paper_id`、URL、状态、尝试次数、路径。
- `documents`：解析状态与页级文本。
- `analyses`：逐篇 JSON（findings/limitations/effect sizes 等）。
- `quotes`：原句 ID、页码、文本，供回源。
- `c_tier`：C 层元数据分类（topic/relevance/language/study_type/reason）。

WAL + `busy_timeout=60000`；多进程写库时先取写锁再写，避免“推理跑完、写库失败白跑”。

## 3. 去重策略

保守、可逆：

- DOI 完全相同，或
- 标题 + 年份 + 期刊完全相同。

命中后只写 `canonical_id`，不物理删除；分析查询跳过 `canonical_id IS NOT NULL`。不做相关性删除，避免把边界文献误踢。

## 4. L1 抽取原则

- 输出严格 JSON，字段固定；解析失败重试一次，仍失败标记 `error`。
- 每条 finding 必须带 `quote_id`；引文来自原文块，保留页码。
- 数字（样本量、效应量、p 值）回源校验；对不上就降置信度。
- 低置信度拒评，不猜。
- 输入按 token 预算截断（8K–10K），不按字符数；超长论文分段后合并。

## 5. C 层分流

- 目的：把背景论文从 4B 的 A/B 队列里拿出来，降低 L1 压力。
- 规则：按标题+摘要算优先级；P3/P4 进 C 层，P0–P2 留给 4B 全量。
- 4B 关闭思考，单篇 0.4–0.6 秒；只写 `c_tier`，`analyses.status='c_tier'`。
- 候选查询必须限定已解析论文，并按 SQL 过滤已分类项；否则会反复抓到未解析的核心论文，误报“没有候选”。

## 6. L1.5 / L2 / L3

- L1.5：从全文中抽学习过程的定量描述（训练时长、间隔、次数、前后测）；与 L1 分开跑，避免 prompt 混杂。
- L2：TF-IDF + KMeans 聚类，离线、分钟级；只做压缩，不下结论。
- L3：9B 按簇起草；27B 只对冲突、高影响、低置信度样本终审；最后过确定性门（引文存在、数字回源、字段完整）。

## 7. 运行与可观测

- 每个阶段独立循环进程；日志落盘，支持断点续跑。
- `gpu_music_pause` 之类的暂停文件：在每篇开始前检查，在请求边界让路，不中途抢占。
- 调度看 `/slots`，不看 `requests_processing`。
- 内存守卫阈值 512MB；低于阈值暂停，避免 OOM。
- 看门狗只做初检和重启；权限外的问题再升级。

## 8. 质量门

- JSON 合法率、引文回源率、数字回源率。
- 人工抽检：A 层药物/指南类 20%。
- 单篇结论不得直接进产品决策；只产出证据、矛盾与可验证假设。
