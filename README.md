# car-kg — 汽车维修知识图谱（Books KG 试点）

本仓库整理自 `kaicreator-mm/kg-data` 提交 `ffe588bb1db292ebeabec24890555ec916aacc54`，是 Google Drive “Books” 目录汽车维修 PDF 的**章节级知识图谱**产物。整理时间（UTC）：2026-11-30T02:51:51+00:00。

## 当前状态（不要当成完成品或已审知识库）

- 19 本书有 BookGraph；MasterGraph 合并 7127 条断言、3622 个实体。
- 已处理页 426/5004（按当前已开书的页数合计口径），Books 目录共 765 个唯一 PDF fileId，其中 745 本尚未开始，1 本为空扫描。
- **没有一本书完成全页处理**；所有书 `BOOK_IN_PROGRESS`；所有断言 `EXTRACTED_UNCHECKED`；独立专业评审 **NOT_RUN**。
- 合并只做“同标签/同类型实体候选”登记，未自动合并冲突；见 `integrated/automotive-books/entity-alignment.yaml`、`conflicts.yaml`。
- 车型/年款/发动机/变速器适用范围若原书未写明，则留空；不从模型常识补齐。正文来源与模型推断分开标记。

## 目录

- `books/<Drive fileId>/`：每本书一个包
  - `book-graph.yaml`：规范 BookGraph（实体、断言、边、证据、章节、覆盖统计）
  - `book-graph.jsonld`、`nodes.csv`、`edges.csv`、`claims.csv`、`evidence.csv`、`knowledge.md`：派生视图
  - `manifest.yaml`：书名、源 PDF SHA-256、页偏移、章节范围、原文门禁摘要
  - `page-ledger.yaml`：逐页处理台账（未处理页也保留）
  - `chapters/<chapter_id>/`：规范化章节投影（claims/evidence）
  - `checkpoints/`：章节检查点
  - `rights-audit.json`：原文重合审计结果
  - `qa-report.md`、`toc-coverage.yaml`
- `integrated/automotive-books/`：MasterGraph 与全局派生视图、源清单、合并台账、覆盖报告、成本事件
- `INDEX.md`：逐书索引与统计
- `SOURCE.json`：本次整理的来源与统计快照

## 主要字段与证据等级

断言包含 `subject_id / predicate / object_id 或 value / statement / source_kind / evidence_ids / qualification_status / applicability / conditions / counterexamples / unknowns`。
`source_kind` 区分 `BOOK_BODY_DIRECT`、`BOOK_FIGURE_DIRECT`、`BOOK_TABLE_DIRECT`、`BOOK_FORMULA_DIRECT`、`TOC_DIRECT`、`MODEL_INFERENCE`。
证据记录包含 PDF 页索引、印刷页码、定位说明、读图/读文者与观察摘要；页面观察和原始 OCR 文本留在本地，不公开。

## 权利与公开范围

- 本仓库**不含**原书 PDF、页图、Markdown 图书、逐页观察、可恢复 OCR 或长段原文；只含改写后的短知识断言与定位信息。
- 原文门禁：公开文本字段与本书语料的最长连续相同字符不得 ≥25；各书 `rights-audit.json` 记录阈值、字段数与结果。
- 扫描书以 OCR 层为语料，测得重合是**下界**；《汽车驾驶的宝贵经验》使用主会话看图转写语料（繁简归一）。
- 源书权利状态标为 `UNKNOWN`；文件名含镜像标记的书也只在本地处理。二次使用本仓库内容时，请自行评估源书与数据使用权利。
- 早期版本曾在 kg-data 历史提交中夹带原文；当前快照已经门禁清理，但**历史提交未重写**。本仓库只取当前快照。

## 重新生成与追溯

来源 Issue：`kaicreator-mm/parts-system#62`；Skill 问题记录：`kaicreator-mm/kg-data#1`。
每本书 `manifest.yaml` 记录 `source_sha256` 与 `graph_revision`，可与本索引逐条对账。
