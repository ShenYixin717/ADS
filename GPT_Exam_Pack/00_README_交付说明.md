# ADS2 GPT 考试备选包 — 交付说明

生成日期：2026-12-23
用途：把 ADS2 课程材料整理成 GPT 可读取的上下文包，作为开卷 coding challenge 的备选查询/复习方案。

---

## 一、包内结构

```
GPT_Exam_Pack/
├─ 00_README_交付说明.md              ← 本文件
├─ ADS2_GPT_Context.md                ← 全量单文件汇总（约 110–120k tokens；深度查资料用）
├─ ADS2_GPT_Context_Lite.md           ← 轻量单文件汇总（约 20–25k tokens；日常问答/出题推荐）
├─ 01_Exam_Arrangement/
│   ├─ 考试安排与最后一课.md           ← 最后一课录音整理（中文速览 + 英文 cleaned transcript + PPT 对照 + 清单）
│   ├─ 最后一课录音整理.docx           ← 同上，Word 版
│   └─ 录音原始转写_带时间戳.txt       ← ASR 原始输出（未清理，便于核对）
├─ 02_Notes/
│   ├─ W1-W15_精简复习笔记.md          ← W1–W15 知识点 + 页码 + 中英术语
│   └─ W1-W15_精简复习笔记.docx        ← 同上，Word 版（15 页）
├─ 03_Lecture_Text/
│   ├─ W01_Introduction_and_R.md
│   ├─ W02_Intuition_and_Probability.md
│   ├─ W03_Sampling_and_Data_Collection.md
│   ├─ W04_Sampling_Practical.md
│   ├─ W05_Sampling_Distributions_CLT.md
│   ├─ W06_Hypothesis_Testing.md
│   ├─ W07_Getting_Cleaning_Data_and_Text.md
│   ├─ W08_Data_Visualisation.md
│   ├─ W09_R_Markdown.md
│   ├─ W10_Comparing_Two_Means_Simulation.md
│   ├─ W11_t-test_How_It_Works.md
│   ├─ W12_t-test_Variants.md
│   ├─ W13_Planning_Analysis_Pipeline.md
│   ├─ W14_Power_Analysis.md
│   └─ W15_OpenBook_Coding_Challenge.md
├─ 05_File_Index.md                    ← 原始 Lecture/Practical/Tutorial 文件索引
└─ 04_Originals/
    ├─ ADS2 course handbook 2026-27.pdf
    ├─ ADS2_Schedule_2026-27 semester 1.xlsx
    ├─ 朋辈辅学_ADS2_李牧轩_261218.pdf
    └─ Lec_1.15_OpenBook_Coding_Challenge.html
```

说明：原始 `Lecture/`、`Practical/`、`Tutorial/` 文件夹保持不动；本包是复制/整理后的副本与文本提取，不破坏原目录。

---

## 二、推荐用法

### 方案 A（最省事，一次上传）

日常问答推荐上传 `ADS2_GPT_Context_Lite.md`（约 20–25k tokens）；需要查原始课件细节时再换 `ADS2_GPT_Context.md`（约 110k tokens）。它包含：

- 本交付说明
- 最后一课录音整理与考试安排
- W1–W15 精简复习笔记
- 录音原始转写
- W1–W15 课件文字提取

适合：让 GPT 当“ADS2 助教”，回答概念、出题、检查答案、生成 cheat sheet。

### 方案 B（更精确，分文件上传）

按需上传：

1. `00_README_交付说明.md`
2. `01_Exam_Arrangement/考试安排与最后一课.md`
3. `02_Notes/W1-W15_精简复习笔记.md`
4. 需要细节时，再上传对应周的 `03_Lecture_Text/Wxx_*.md`
5. 需要原版 PDF/PPT 时，上传原 `Lecture/`、`Practical/`、`Tutorial/` 中对应文件（本包只复制了 handbook、schedule、朋辈辅学和 W15 原始 HTML）。

### 建议给 GPT 的 system prompt

```text
你是 ADS2 (Applied Data Science 2) 的考试助教。
你的知识只来自我提供的 ADS2 资料包，不要编造资料中没有的内容。
回答时：
1. 先给结论，再给依据（引用周次/页码/文件名）。
2. 区分【考点】【易错】【公式】【R 命令】。
3. 若资料不明确，直接说“不确定，需要查原文”。
4. 涉及考试规则时，提醒我以 Blackboard/老师最新通知为准。
```

### 可用的提问模板

```text
请按 W1–W15 的顺序，用表格列出每个主题的：核心概念、必背公式、R 函数、最常见错误。
```

```text
请根据 W15 最后一课和录音整理，给我一份“开卷 coding challenge 考前 60 分钟检查清单”。
```

```text
请用 W5 的 CLT/SEM 内容出 10 道选择题，附答案和解析，并标注对应笔记页码。
```

```text
请检查我的这道题答案：…… 重点看：检验选择、H0/HA、假设检查、结果解释、是否按题目要求作答。
```

```text
请把 W12 的 t-test 变体整理成一张决策流程图（文字版）：单样本/双样本、配对/非配对、等方差/Welch、非参数替代。
```

---

## 三、资料可信度与阅读顺序

优先级从高到低：

1. **官方课程材料**：`Lecture/` 课件、`Practical/`、`Tutorial/`、course handbook、schedule。
2. **最后一课录音整理**：`01_Exam_Arrangement/考试安排与最后一课.md`（根据 2026-12-23 前后录音整理，已校正明显 ASR 误识；地点等不确定处有标注）。
3. **W1–W15 复习笔记**：`02_Notes/W1-W15_精简复习笔记.md`（按 PPT 顺序整理，标注了 PDF 页码/HTML 页码；适合快速查询）。
4. **课件文字提取**：`03_Lecture_Text/`（自动提取，保留原始课件文字，可能有排版噪声/公式乱码；用于核对细节）。
5. **原始 PDF/PPT/HTML**：原 `Lecture/`、`Practical/`、`Tutorial/` 文件夹；图表、代码块以原文件为准。

---

## 四、考试关键信息（来自最后一课录音 + W15 PPT）

- 形式：open-book coding challenge，3 小时，3 道题（不只是写代码），每题 25 分；另 25 分给 R Markdown 文档/格式。
- 现场：Windows 电脑 + 双显示器；桌面有密码保护的考试材料压缩包；密码考前公布；提供 RMD 模板。
- 提交：RMD 文件名和 YAML author 都写 4 位 roll number；不写姓名/学号；提交由 RMD Knit 生成的 PDF（含答案、代码、结果、解释）。
- 允许：中国境内网络、CRAN 安装包、打印/手写材料（手写更推荐）；讲师提到可提前准备 AI 账号/工具（具体以考场规则为准）。
- 不允许：手机、外部存储、外部 app、互相交流/作弊。
- 周四 10:00–12:00：Building 2D 计算机教学实验室的 in-class 试做/测试（具体教室以通知为准）；正式考试在 1 月，具体安排看后续通知。
- 评分重点：读题、按题目要求作答、数据清洗、能回答问题的图、选对检验并写 H0/HA/检查假设、结果讨论（p 值 + 效应量/CI + 生物学意义）、Knit 成 PDF。

---

## 五、已知限制/请核对

1. **录音转写是 cleaned transcript，不是逐字稿**：删除了口头填充词，修正了明显 ASR 错误；不确定处用 `[?]` / `[??]` 标注。
2. **周四地点**：录音开头明确提到 Building 2D 的 computer teaching laboratory；结尾说“会写清楚具体地点，周四 10–12”，具体教室请以老师通知为准。
3. **正式考试日期**：录音说在 1 月，具体日期/地点以 Blackboard/邮件通知为准。
4. **AI 使用规则**：录音暗示可用 AI/可提前设置 AI 账号，W15 PPT 的 Allowed 列表只明确写了 internet/packages/printed materials；**建议考前向老师确认是否允许浏览器 AI、是否允许 API/harness/Codex 等工具**。不要安装外部 app，不要共享账号/密钥。
5. **W5 课件为图片型 PDF**：`03_Lecture_Text/W05_*.md` 是根据幻灯片内容整理的要点，不是逐字提取；原 PDF 在 `Lecture/ADS2_Lec_1.5_*.pdf`。
6. **W1–W14 笔记**基于 2026–27 Lecture 课件；如果老师考前补充新内容，以 Blackboard 最新版本为准。

---

## 六、交付记录

- 已生成 `ADS2_W1-W15_Lecture_精简复习笔记.docx`（15 页，中文约 7,348 字，含英文术语约 9,884 字）。
- 已生成 `ADS2_OpenBook_Coding_Challenge_最后一课录音整理.docx`（5 页，约 4,232 词）。
- 已将两份文档转为 Markdown，并生成 `ADS2_GPT_Context.md` 单文件汇总。
- 已提取 W1–W15 课件文字到 `03_Lecture_Text/`（W4 无 lecture，W5 为图片型课件要点）。
- 已复制 handbook、schedule、朋辈辅学 PDF、W15 原始 HTML 到 `04_Originals/`。
- 原 `Lecture/`、`Practical/`、`Tutorial/` 文件夹未改动。
