

---

# FILE: 00_README_交付说明.md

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


---

# FILE: 考试安排与最后一课.md

ADS2 Open-Book Coding Challenge：最后一课录音整理

Open Book Exam Preparation Arrangement.m4a（约 59 分 12 秒）· 结合 W15 PPT

录音来源：Open Book Exam Preparation Arrangement.m4a；时长约 59 分 12 秒。

整理说明：以下为根据录音整理的文字稿（cleaned transcript），删去口头填充词与重复，修正明显 ASR 误识（如 coding challenge、R Markdown/RMD、PDF、roll number、knit、LaTeX 等）；不确定处用 [?] 标注。不是逐字逐句的法庭记录，但保留讲师原意与关键细节。

对照材料：W15《Preparing for the Open-Book Coding Challenge》PPT（2026-12-21）及本课程 W1–W15 复习笔记。


# 一、考试安排速览（中文）

形式：open-book coding challenge，3 小时，3 道题（不只是写代码），每题 25 分；另 25 分给 R Markdown 文档/格式（PPT 明确：document everything in R Markdown 25%）。

现场：Windows 电脑 + 双显示器；桌面有密码保护压缩包（密码考前公布）；内含考试材料和 RMD 模板；先检查文件是否齐全。

命名：把 RMD 文件名改成你的 roll number（4 位数字）并在 YAML author 里也写 roll number；不要写姓名/学号。

提交：PDF（由 RMD Knit 生成），包含答案、完整代码、结果与解释；不能包含任何可去匿名化的信息。

允许：按中国网络规定上网、安装 R 包、带打印/手写材料（手写更推荐）；不允许：手机、外部存储、外部 app、互相交流。

软件：RStudio + R；基础包足够；tidyverse（dplyr、ggplot2、tidyr、stringr、lubridate）、rmarkdown、knitr、tinytex；需要额外包尽量考前申请安装。

评分重点：数据导入/诊断/清洗；能回答问题的图；选对检验并解释、写 H0/HA、检查假设；结果讨论（p 值 + 效应量/CI + 生物学意义）；格式清晰可读。

重要提醒：严格按题目要求作答（要求 simulation 就不要用检验替代；要求单侧就不要用双侧）；RMD 随时保存到硬盘；周四 10:00–12:00 有 in-class 机房试做/测试；正式考试在 1 月，具体安排看通知。


# 二、录音文字整理（cleaned transcript，保留原意）


## 00:00–01:07　开场：本周主题与周四机房安排

Good evening. This week we are dedicating the lecture to preparation for the open-book coding challenge. Let's discuss what we need to prepare. On Thursday, I will invite you to come to the computer teaching laboratory in Building 2D. You will be able to sit there, try the computer classroom, and try to answer one question. Then we will discuss how you are supposed to answer that question, based on our experience. Today we will just have a brief discussion; everything is very simple and straightforward.


## 01:07–02:13　考试结构、网络与禁用设备

You get three hours. In these three hours you get three problems, three questions. Each question is worth 25 points. The remaining 25 points are for the documentation/formatting of your R Markdown report. So there is absolutely nothing special, nothing difficult.

The internet will be open for anything that is allowed in China. However, you are not allowed to use your phones, external storage devices, or external apps on the computer. You are also not supposed to talk to each other — in person, or through phones, messengers, social networks, or anything like that.


## 02:13–04:31　现场设备、加密材料与 RMD 模板

You will receive a computer with Windows. If you normally work on Mac or Linux, try to practice on Windows at least for the coding challenge. The computer will have two monitors, which will greatly improve your working experience.

On the computer you will find a password-protected archive with the exam materials, probably on the desktop. The password will be revealed just before the beginning of the exam. When you arrive at the computer classroom, the first thing is to check that this archive is there. Inside you will get the actual materials and an RMD template that you are advised to use. You need to change the file name to your own roll number, and you need to indicate your roll number inside the document. So you write your roll number twice: in the file name and in the author field of the YAML header. This is done so that we can identify who submitted the work. In the past some students submitted without writing who they were, which created problems for the course team. Please do not do this.


## 04:31–06:20　提交物：PDF + 完整代码

What do you need to submit? You need to submit a PDF file with your answers and complete code — except anything that can de-anonymize you. You must not provide your name or anything that can reveal your identity in any way. You must provide your roll number only; that is it.

The PDF should be generated from your RMD file. You create an RMD, write your code, press the Knit button, and it converts the RMD file into a PDF file. The PDF will contain your code, the results of this code, and your interpretation of the analysis. Please submit this.


## 06:20–09:14　规则、课程材料与保存

No cheating. As I said, do not talk to each other, do not talk to other people, do not use social networks, messengers, websites, or anything like that. The tasks are based on the course materials: lectures, practicals, problem sets. This means problem sets are highly recommended to solve, practicals are highly recommended to solve too, and lectures are highly recommended to check carefully. It is up to you, but it is highly recommended to review them.

When you work with an RMD file, save it somewhere on the computer — a local copy on the hard drive. Every year there is at least one person who does not do this, and at the end of the exam, RStudio crashes or something crashes, and the file was only in a temporary folder. Then there is nothing to recover. So please save your RMD file somewhere on your computer before it starts crashing, and save your progress from time to time.


## 09:14–12:33　软件环境、额外包与允许/禁止物品

You get RStudio and R. I am not sure whether it will be the latest version, but an older/stable version is usually absolutely fine. The basic packages that are installed are enough to solve all of the questions. If you feel uncomfortable with the basic packages, you can install additional packages; you can use the internet / CRAN. If you have anything you would like to have installed on all computers, please ask before the exam. Before the New Year it is easier to arrange; after the New Year it is hard because the computer classroom engineer needs time to set everything up. In any case, the basic packages are perfectly enough.

What is allowed: internet access, installing external packages, bringing your printed or handwritten materials — handwritten is the preferred way. What is not allowed: using your phone, external storage devices, external apps on the provided computer. Internet is allowed within Mainland China.


## 12:46–19:13　评分期望与本学期主题

What do we expect you to know and be able to do? We have spent several weeks learning how to handle data and perform data cleaning. You definitely must be able to import data into R — do not come and say that read.csv does not work. If the function does not work because you did not write the correct syntax, that is your problem. You must be able to perform data diagnostics and data cleaning. You must be able to create illustrative plots using base graphics or ggplot2; either approach is marked in exactly the same way.

You must be reasonably familiar with the main analytical approaches used during this semester. What did we study? R basics; probability basics and probability distributions; sampling and sampling distribution; hypothesis testing; data cleaning; data visualization; t-test and alternatives (including the Mann-Whitney U test); R Markdown; understanding of the data analysis pipeline; power analysis. You need at least the basic idea behind each of these topics.

Also, at the very beginning of the course, whether you remember it or not, you had basic probability calculations. Basic probability laws and different probability distributions — binomial probability, normal distribution, and some other distributions — may be quite useful during the exam. If you feel there are gaps in these topics, there are resources and teachers available.


## 20:08–25:29　图形不是唯一：diamonds 案例与“图要回答问题”

Plots are not that unique; making plots is an art. Let's consider the question you tried to solve during the data visualization week, using the diamonds dataset. We wanted to analyze the price of diamonds based on their size/carat and cut quality. I prepared several plots. In your opinion, is there any plot that answers the question — describes the dependence of the price of diamonds on their size and cut?

Some plots are semi-decent, but not good. The color choices are unusual; bright blue dots are hard to see. The top-left plot is pointless; it doesn't answer any question. The top-right plot describes the dependence on size but doesn't answer anything about cut quality; it gets some support but not a very high score. The bottom-left and bottom-right plots can get some score, but not very high; they describe one aspect but fail to answer the full question. Good plot or bad plot is not that unique: if the plot fails to answer the question, it is not the best plot.

During the exam we usually do not mark down just because a plot is not polished, but labels that are too small or unclear can definitely reduce your marks. Read the question carefully. If you are asked to do something, do it. If you are asked not to do something, do not do it in the way that is mentioned; find another way.


## 25:29–32:24　严格按题目要求作答；统计假设怎么写

If the question explicitly asks you to use simulations, and you use a statistical test instead, you might get a p-value that is even more accurate, but you did not answer the question you were asked. Your score may be reduced. If you are asked to name at least N possible ways in which the study could be improved or followed up, write at least that many. Do not just write 'increase the sample size'; if you say that, you need to explain why and provide a proper power analysis — how much you want to increase the sample size. Be a little more creative.

If you are asked to choose an appropriate statistical test and explain your choice, formulate the correct hypotheses, and check the assumptions for this test, write very explicitly: which test you choose, why you think this test is appropriate, what H0 and HA are, and check the assumptions. Be clear, but not too long. Read the worksheet.

If you are explicitly asked to do the analysis in a certain way, do it that way. If you are asked not to use a particular method, use something else. If you do something else instead, you will be marked less, because there is a clear request.


## 32:24–35:15　RMD 命名与保存

RMD to RMD file: please write your roll number only. The file must be named with your roll number; it must be your roll number, not something else. In the title of your file, write your roll number and finish with .Rmd. Nothing else. In the author field of the header, write your roll number — four digits. Do not write your name or student ID anywhere in the document. Title you can change if you want, but your answers must be labelled with your roll number, both in the file name and in the author field.

Whenever you unpack your archive, save the RMD file on the hard drive; make a local copy. There were situations when students' RStudio crashed and the file was only in a temporary folder. So save it locally before you start working.


## 35:15–39:35　数据清洗与连续数据的图型选择

The data in the coding challenge can be dirty in any possible way. There may be duplicates, strange values, missing values, and so on. Please understand possible ways your data can be bad and what can be wrong with the data. There are standard maneuvers that you may need to use. If the prompt says 'check your data carefully', it is very likely that something is wrong with the data. We generally expect you to use clean data; if you still decide that the data are fine, explain why.

How do we describe continuous data? If the independent variable is categorical and the data are unpaired, use boxplots, whisker plots (+SD/SE/CI/IQR), or strip charts. If the independent variable is categorical but the data are paired, you want to highlight the fact that the data are paired — use the same plots with the points linked, or a histogram of the differences. If the independent variable is continuous and the dependent variable is continuous, use a scatter plot; a trend line is helpful. If the variable is categorical, use bar charts, tables with percentages, or pie charts. These are pretty much standard choices.


## 39:35–43:49　图形可读性、检验选择与单侧/双侧

Make the plots beautiful and readable: change the title, label axes with units, make labels large enough. The more beautiful and clear your plot is, the better score you are going to get. The plots are supposed to be used on an A4 page; labels that are too small are a disadvantage and can reduce marks.

To analyze different kinds of data, there are many recommendations and charts for choosing statistical tests. This semester we were mostly focused on continuous data with categorical grouping variables; in most cases, t-test or alternative tests should be applied. If the task explicitly asks for simulations, use simulations.

Why do we want you to write statistical hypotheses? We want you to demonstrate that you understand how the respective test works, not just do it mechanically because you heard it is used in these circumstances. Some approaches (such as bootstrapping) require you to understand what you are doing. In some cases, a one-sided hypothesis must be used correctly. If the task asks you to run a one-sided test and you use a two-sided test, you will get a lower score. If there is no particular requirement, the two-sided test is usually the appropriate choice.


## 44:23–49:35　如何讨论结果：不要只写 p 值

When you discuss your results, do not present only a p-value. Include estimates, the magnitude of the difference, confidence intervals, and explain what the result means. You are not only data analysts; you are also biologists / biomedical informatics students, so you need to write something about what your results mean from the biological point of view.

If you think the power of the study is not good enough, you can say that the study requires a higher sample size. But then you need to explain why and provide the power analysis: explicitly state the power, the effect size, and how many replicates/samples should be added. If you mention sample size without this explanation, it is not enough.

Don't write memoirs. I don't want to read a whole novel — this is a coding challenge, a simple assignment. Be precise and reasonably short. AI can generate a huge text, but I don't want to read all of it. We want your own story and your own discussion.


## 49:35–51:13　考前准备

Before the exam, set up your AI accounts and everything else you may need. Do not forget to write cheat sheets, review materials, and write down useful coding manuals. This part is reasonably simple.

One more important thing: learn to knit R Markdown and produce the PDF. In the context of this coding challenge, you need to know how to knit R Markdown and convert it to PDF. Practice it. Be aware of the possible limitations of R Markdown and, more importantly, LaTeX.


## 51:13–58:33　LaTeX 问题与 Knit 失败的兜底

Remember that LaTeX normally does not like anything except basic ASCII/normal characters. It does not really like non-ASCII or Chinese characters. If you encounter weird characters somewhere, you need to find a way to overcome the problem: remove the character, change the font, or use another output route. You can also use Microsoft Word/HTML to generate a PDF instead of LaTeX. My personal preference is LaTeX-generated PDF, but I do not mark lower for using Microsoft Office or another way to generate a PDF. We just want to see that you are able to generate a PDF using R Markdown. Next year there will be a course about LaTeX.

If Knit fails, check the error messages and the intermediate steps: check whether the .md file was generated, whether your code was executed, and whether there are weird characters in the text. Try to solve it yourself or with AI. In any case, if you fail to knit your code and you cannot solve the problem, let me know. In my experience, in most cases the problem is not with the software or hardware but with the user. However, last year there were situations where I needed to be involved. If you encounter a problem you cannot solve, you can call me; maybe I can help, or I can record it so you can apply for exceptional circumstances. In the worst case, submit whatever you have: an RMD file or an R script is fine. You will get a penalty, but it is not severe — maybe up to five points. If you write good code but fail to knit, it is more acceptable than writing bad code.


## 58:33–59:13　周四地点与结束

I will write the exact location where you need to go. It will be in the building [??], from 10 to 12 on Thursday. [The opening mentioned the computer teaching laboratory in Building 2D; the exact room should be confirmed in the announcement.] Thank you for your attention.


# 三、与 W15 PPT 的对照：录音补充/强调了什么


| PPT 位置 | 主题 | 录音补充/强调 |
| --- | --- | --- |
| Slide 4 | 考试概览（3 题 ×25% + R Markdown 25%，3 小时） | 口述“rest 25 points for formative/formatting”；结合 PPT 理解为 R Markdown 文档/格式 25%。 |
| Slide 5 | 现场与提交（Windows 双屏、加密包、RMD 模板、PDF） | 强调先检查压缩包/材料；密码考前公布；PDF 由 RMD Knit 生成。 |
| Slide 6–7 | 可用包 / 允许与禁止 | 基础包足够；额外包尽量考前申请安装（新年后难安排）；手写材料更受推荐。 |
| Slide 9–10 | 评分期望与主题清单 | 强调 read.csv 必须会用；基础概率（二项、正态等）可能考；基础统计与 t 检验/替代检验都要会。 |
| Slide 11–13 | Plots are not that unique / Look for the clues | 用 diamonds 案例说明图必须回答问题；配色/标签/可读性影响分数；严格按题目要求（simulation vs test）。 |
| Slide 14 | 提交命名 | 文件名 + YAML author 都写 4 位 roll number；不要写姓名/学号。 |
| Slide 16–17 | 数据清洗 / 连续数据图型 | 提到 duplicates、weird values 等；强调“check your data carefully”是清洗提示；图型选择表逐项讲解。 |
| Slide 19 | 为什么写统计假设 | 要求写清选哪个检验、为什么、H0/HA、检查假设；要求单侧就不要用双侧。 |
| Slide 20 | 讨论结果 | 不要只写 p 值；写效应量/CI/差异大小/生物学意义；提样本量就要做 power analysis。 |
| Slide 21–22 | 备考 / Learn to knit | 提前准备 AI 账号、cheat sheet、代码手册；练习 Knit；LaTeX 对非 ASCII 字符敏感；Knit 失败可提交 RMD/R，扣分最多约 5 分。 |


# 四、考前行动清单（根据录音整理）

1. 确认周四 10:00–12:00 的机房试做/测试地点（开头提到 Building 2D computer teaching laboratory；具体教室看通知）。

2. 复习 lectures、practicals、problem sets；重点练 read.csv、数据检查/清洗、base/ggplot2 画图、t 检验及替代检验。

3. 熟悉基础概率：二项分布、正态分布及其他常见分布；会写 H0/HA，会判断单侧/双侧。

4. 准备 4 位 roll number；RMD 文件名和 YAML author 都只写 roll number，不写姓名/学号。

5. 解压后立即把 RMD 保存到硬盘/本地，并随时 Ctrl+S；不要在临时文件夹里工作。

6. 练习 Knit 成 PDF；准备 Word/HTML 备选路线；遇到中文/特殊字符先删改。

7. 准备手写 cheat sheet：常用 R 命令、检验选择表、画图模板、read.csv/清洗、Knit 选项。

8. 若需额外 R 包，尽快在考前联系老师安装；考试现场不要依赖临时装包。

9. 考试时严格按题干要求：要求 simulation 就 simulation，要求单侧就单侧，要求不用某方法就不要用。

10. 结果讨论写：统计量 + p 值 + 效应量/CI + 生物学意义 + 局限/后续；简洁，不写长文。


---

# FILE: W1-W15_精简复习笔记.md

ADS2 W1–W15 Lecture 复习笔记

按课件顺序 · 知识点标注页码 · 中英术语对照

页码说明：P = PDF 页码；Slide = PPT/HTML 的页序；“1.7”与“Text”分别指 Week 7 的两份讲义。

标记：【考点】高频考点；【易错】易混点；【公式】必背公式；【R】常用命令。


# W1 Introduction and Recalling R（导论与 R 复习）


## 欢迎与本讲目标   P1–3

课程目标：把统计与编程结合起来，用计算机模拟理解概率与统计；培养数据科学思维。

data science 的定义：把 data 转化为 information 的一套流程；不是只“跑代码”。


## 数据与信息（Data vs Information）   P4–7

data：原始事实与测量（raw facts and measurements），分 quantitative（定量）与 qualitative（定性）。

information：给数据加上结构、上下文后得到的结果；例如把点连成图。

【考点】能用自己的话解释 data 与 information 的区别，并举例。


## R 的数据类型与结构   P37–42

基本类型：numeric（数值）、character（字符，需引号）、logical（TRUE/FALSE）。

结构：vector 向量（同一类型的一维序列）、matrix 矩阵（二维）、data frame 数据框（每一列是一个向量，各列类型可不同）。

data frame 用于数据导入与绘图，是最常用的数据容器。


## R 数据导入与检查   P43

课程中主要使用 CSV：read.csv() 导入。

【R】read.csv()、class()、head()、tail()、str()、summary()、dim()。

【易错】向量只能存同一种类型；"15" 是 character；15 == "15" 为 TRUE（隐式转换），但 "15" + 2 会报错。


# W2 Intuition and Probability（直觉与概率）


## 把世界数字化   P4–10

多数数据是数字：通过测量（measuring）与计数（counting）得到；但有些量太大或难测量。

保持对数字含义的直觉；先问：我的问题是什么？能测/能数什么？已有数据是什么？数字与问题如何关联？

判断答案时要考虑：测量质量、计数是否足够、X 与 Y 是否真的不同；概率帮助判断数字的价值。


## 估计练习与概率直觉   P11–15

估计练习（estimation exercises）：例如“你和旁边的人共同祖先生活在多久以前”“从海宁走到爱丁堡要多久”。

关键不是精确答案，而是学会拆解问题、做合理假设、给出数量级。


## 直方图（Histogram）与分箱   P16–21

histogram 用 bins（组距/分箱）展示连续变量的分布；hist(data, breaks=..., col=...)。

bins 的数量/宽度会改变外观与解读；不要只看一种分箱就下结论。

【考点】直方图适合看分布形状、集中趋势、偏态与异常值。


## 均匀分布与 iris 数据集   P22–30

均匀分布 uniform：runif(1000, 0, 20) 生成 0–20 之间等可能的值；直方图大致平坦。

iris 数据集：Sepal.Length/Width、Petal.Length/Width、Species；用 head()/tail() 查看，summary() 概括，unique() 查看类别。

分组画直方图（如按 Species 分面/分色）可看出亚群差异。


## 几何/指数分布与神经元 ISI   P31–36

几何分布 geometric：首次成功所需的试验次数，如掷骰子直到出现 6；指数分布 exponential 是连续版本；两者都右偏、长尾。

神经元 inter-spike interval（ISI）直方图类似指数/几何分布；数据分析常关注“数据如何偏离随机模式”。

【R】set.seed()、rnorm()、runif()、rgeom()、rexp()、sample()、replicate()。

【易错】几何/指数分布不是正态；随机模拟要设 seed 以便复现。


# W3 Sampling and Data Collection（抽样与数据收集）


## 从总体到样本   P8–11

population（总体）是我们想了解的全体；sample（样本）是实际观测到的子集。

parameter（总体参数，如 μ、σ、比例）通常未知；statistic/estimate（样本统计量，如 x̄、s、p̂）用于估计参数。

inferential statistics（推断统计）：用样本信息推断总体。


## 抽样示例——样本与总体的差异   P12–33

从总体反复抽样，样本的分布/均值/离散程度不会与总体完全一致。

样本量、抽样方式都会影响样本与总体的接近程度。


## 抽样误差（Sampling Error）   P34–39

即使抽样完全随机，样本也不会精确等于总体；样本与总体的差异叫 sampling error。

这里的 error 是“与真值的差异”，不是“操作错误/mistake”。

样本量越大，抽样误差通常越小（W5 用 SEM 定量说明）。


## 抽样偏差（Sampling Bias）   P40–46

若总体中某些个体被抽中的概率高于其他个体，就存在 sampling bias（系统性偏差）。

1948 年美国大选：Chicago Daily Tribune 电话民调预测 Dewey 胜 Truman；电话拥有者偏向富裕，属于 undercoverage（覆盖不足）。

其他偏差：只调查医院记录（selection/ascertainment bias）、街头拦人/告示招募（voluntary response/self-selection bias）、有引导性的问题或非匿名调查（response bias）。

【考点】区分 sampling error（随机波动，增大 n 可减小）与 sampling bias（系统偏差，增大 n 不能消除）。


## 识别与避免抽样偏差   P47–49

设计研究前问：谁被邀请？从哪里找样本？如何收集？纳入/排除谁？处理组与对照组怎么分配？谁可能退出、为什么？

理想样本是 random sample（随机样本）：总体中每个个体有相等被抽中的概率；目标是 representative sample（代表性样本）。

场景练习：Prof. Getafix 研究苏格兰年轻人药物使用——医院记录、街头拦人、图书馆告示各有何种偏差？


# W4 Sampling and Data Collection：Practical/Tutorial（无独立 lecture）


## 本讲说明   —

W4 没有单独的 lecture；内容在 practical/tutorial 中继续练习 sampling 与 data collection。

复习重点沿用 W3：population vs sample、sampling error vs sampling bias、random sample/representative sample。

【考点】若考试出现“sample 是否 representative”“偏差来自哪里”，按 W3 的清单逐项检查。


# W5 Sampling Distributions and the Central Limit Theorem（抽样分布与中心极限定理）


## 正态分布与 68–95–99.7 法则   P2–11

本讲目标：理解 sampling distribution（抽样分布）、standard error of the mean（SEM）、normal distribution（正态分布）与 CLT（中心极限定理）。

关键问题：样本均值能否代表总体均值？波动有多大？

正态分布：钟形（bell-shaped）、关于均值对称；mean = median = mode；记作 X ~ N(μ, σ²)。

68–95–99.7 rule：约 68% 落在 μ±1σ，95% 落在 μ±2σ，99.7% 落在 μ±3σ。

【R】rnorm()、pnorm()（如 pnorm(1.96)≈0.975）、qnorm()（qnorm(0.975)≈1.96）。


## 抽样分布（Sampling Distribution）   P12–30

从同一总体重复抽取大小为 n 的样本，记录每次的样本均值 x̄；这些 x̄ 的分布叫 sampling distribution of the mean。

抽样分布的中心在 μ（x̄ 是 μ 的无偏估计 unbiased estimator）；其离散程度比原始总体小。

样本量 n 越大，抽样分布越窄、越集中。


## 均值标准误 SEM 与 SD 的区别   P31–34

【公式】SEM = σ/√n；用样本标准差估计时为 s/√n。σ 越大 SEM 越大；n 越大 SEM 越小（按 √n 缩小）。

SD（standard deviation）衡量数据集中个体值的离散程度；SEM 衡量样本均值估计总体均值的精确度（precision）。

【易错】SD 与 SEM 是不同概念、不同数值；SEM 不是“样本的标准差”。


## 中心极限定理（CLT）   P35–45

CLT：从任意分布（均值、方差有限）中独立抽取 n 个随机变量，当 n 增大时，样本均值（或总和）的抽样分布趋近正态分布。

抽样分布的均值仍为 μ，标准差为 σ/√n；课件引文用“n > 50”作示意，常用粗略经验为 n > 30；偏态很强或重尾时需要更大 n。

【考点】CLT 说的是“样本均值的分布”趋近正态，不是原始数据变成正态；n 增大改变的是抽样分布宽度，不改变中心 μ。


# W6 Hypothesis Testing（假设检验）


## 为什么需要统计检验？   Slide 1–6

直觉（intuition）有用，但容易受偏见和过时信息影响；小样本的均值差异可能只是随机噪声。

解决方案：在收集数据前先形成问题与预测，用客观的 hypothesis testing 流程判断。


## 假设检验的步骤   Slide 7

提出 H0 与 HA → 设计实验、选显著性水平 α 并收集数据 → 概括与可视化 → 假设 H0 为真时数据会怎样 → 计算检验统计量与 p 值 → 解释并作决定。

【考点】顺序题：先定假设与 α，再看数据；不能看完数据再改假设或改单双尾。


## 原假设 H0 与备择假设 HA   Slide 8–16

H0（null hypothesis）：“nothing is happening”，如两组均值相等、均值等于某常数、治疗与安慰剂效果相同。

HA（alternative hypothesis）：“something is happening”，如两组不等、存在差异。

例子：瑞典学生 vs 教授 vs 黑猩猩（随机猜对 5 题中的 2.5 题）；教授 vs 黑猩猩 p=0.38，不能拒绝 H0。


## p 值的定义与解释   Slide 17–21

p 值：若 H0 为真，观察到与当前数据一样极端或更极端结果的概率（P(data or more extreme | H0)）。

判断规则（惯例 α=0.05）：p < α 拒绝 H0；p ≥ α 不拒绝 H0（fail to reject H0）。

【易错】p 值不是“H0 为真的概率”；p 值不告诉你效应大小，也不说明结果是否重要；不能写“接受 H0/证明 H0”。

小测验：p=0.03 表示“若 H0 为真，出现这种极端数据的概率是 3%”，不是“H0 为真的概率是 3%”。


## 第一类/第二类错误与临界值   Slide 22–25

Type I error（α）：假阳性——H0 为真却拒绝 H0。

Type II error（β）：假阴性——H0 为假却未拒绝 H0；power（统计功效）= 1 − β。

降低 α 会提高 β；增大样本量或效应量可提高 power。

临界值 critical value 与拒绝域 critical region；显著性水平不一定是 0.05。


## 假设检验的总结   Slide 26

步骤：提出假设 → 选显著性水平 → 计算临界值 → 计算检验统计量 → 计算 p 值 → 作决定（拒绝或不拒绝 H0）。

【考点】“fail to reject doesn't mean no difference”；统计检验不能把结论变成“真理”。


# W7 Getting/Cleaning Data & Working with Text-based Data（数据清洗与文本数据）


## 为什么清洗数据？原始数据是什么？   1.7 P1–4

真实的数据科学大量时间在做数据清洗，而不是直接建模。

raw data（原始数据）：没有经软件处理、没有修改数值、没有删除数据、没有汇总。

例：RNA-seq、流式细胞术、图像分析、HTML 抓取、观察记录等。


## “脏”数据与“干净”数据   1.7 P5–8

脏数据常见问题：多余特殊字符、错误数据结构、重复行、拼写错误、空白、缺失值、用 0 代替 NULL/NA、其他不准确、结构不佳。

干净数据：无重复、无错误、相关（无多余字符）、数据类型合适、异常值已识别/理解、符合 tidy data 结构。

【考点】能列举 5–6 类 dirty data 问题，并说明如何处理。


## 整洁数据（Tidy Data）与宽/长格式   1.7 P9–15

tidy data：每个 variable 是一列，每个 observation 是一行，每个 observational unit 是一张表。

wide format（宽表）与 long format（长表）可以互换；宽表适合展示，长表适合 ggplot2/建模。

tidy data 的优点：易处理、格式清晰、易于在不同平台间迁移（R、Excel、Python 等）。


## 数据清洗四步   1.7 P16–21

Screen（筛查）：系统检查数据，寻找缺数据、多余数据/重复、异常值、奇怪模式。

Diagnose（诊断）：判断原因——缺失、录入错误/拼写、或“看起来奇怪但实际正确”。

Treat（处理）：保留、修正、删除（避免 cherry-picking，要有理由）、重复测量。

Document（记录）：每一步都写 change log：表/列/行、日期、修改人、旧值→新值、原因；让合作者可追溯。


## R 中的数据检查与 tidyverse   1.7 P22–36

base R 检查：str()、dim()、anyNA()、anyDuplicated()、head()、tail()、names()、colnames()、attributes()。

dplyr：select()、relocate()、rename()、filter()、slice()、mutate()、transmute()、arrange()、group_by()、summarise()；管道 %>%。

tidyr：gather()/spread()（旧版）、separate()；新版对应 pivot_longer()/pivot_wider()。

例：WHO TB 数据先 gather 成长表，再 separate 出 Form/Sex/Age，再 filter/summarise。


## 字符字符串（Character Strings）   Text P1–15

字符串必须加引号："Text string"、'It is also text'；class("15") 是 character。

【R】paste()、nchar()、strsplit()、toupper()、substring()、gsub()、grep()、gregexpr()。

正则 regex：^A[UT]G 表示开头为 A、第二位为 U 或 T、第三位为 G；转义 escape：\n 换行、\t 制表、\r、\b。


## 日期（Dates）   Text P16–20

Sys.Date() 返回 Date 类；默认显示年-月-日；as.Date() 把字符串转日期。

非默认格式必须给 format：as.Date("01/01/25", format="%d/%m/%y")；不写 format 可能解析成 0001-01-25。

日期可相减；difftime()/as.numeric(difftime()) 得天数；R 内部用 Unix timestamp。


## 因子（Factors）与数值分组   Text P21–25

factor(x, levels=..., ordered=...)：levels 决定类别顺序；未列入 levels 的值变 NA；底层是整数编码（unclass 可见）。

因子可用于分组统计与箱线图排序；有序因子（ordered factor）表达顺序（WT < Het < KO）。

cut() 可把连续变量按分位数分组，例如 cut(blood_glucose, breaks=quantile(...), labels=c("Q1",..."Q5"))；会损失部分信息，但便于分析。

【易错】日期格式、因子 levels、gather/spread 旧函数、cut 的分组边界。


# W8 Data Visualisation in R（数据可视化）


## 为什么要可视化？好图的标准   P3–5

作用：在有限空间展示大数据、提供更多信息（计数/分布/趋势/异常）、讲故事（关系、有趣区域、决策）。

好图：让设计服从数据、不篡改数据、n 小就展示个体点、坐标轴标单位、文字可读、注明来源、色盲友好。


## 如何选择图型？   P6

单个连续变量分布 → histogram/density；连续变量按组比较且 n 小 → 点 + 汇总；n 大 → boxplot/violin。

两个连续变量 → scatter plot；点很多 → transparency/binning；类别计数或比例 → bar chart。

偏态数据（浓度、计数）考虑 log scale。

【考点】给出数据类型与研究问题，能选择合适图型并说明理由。


## 误导性图表   P7–10

柱状图截断坐标轴会夸大差异；只画均值柱会隐藏 n、离散程度与异常值。

饼图角度/面积难比较；双 y 轴易制造虚假关系；3D 效果与 rainbow 配色扭曲感知。

【考点】“same data, different impression”：同一数据用不同坐标轴/图型会给出不同印象。


## Base graphics 基础绘图   P11–32

流程：整理数据 → par() 设图形参数（mar、mfrow）→ plot()/hist()/boxplot()/stripchart() → 加 lines()/points()/abline() → axis()/title()/text()/legend()。

参数：pch 点形、cex 大小、las 坐标标签方向、col 颜色、log="xy" 双对数、adjustcolor(..., alpha.f=...) 透明度。

例：散点图 plot(crp ~ il6, data=cohort, pch=16, col=adjustcolor(pal[severity], 0.3))；回归线 abline(lm(crp ~ il6, data=cohort))。

分组：par(mfrow=c(2,3)) 多面板；subset() 分组；tapply() 求分组中位数；小样本用 stripchart() + jitter + 中位数。


## ggplot2 图形语法   P33–43

图层：data（数据框）→ aesthetic mapping aes()（x、y、colour、size 等）→ geoms/stats → scales → facets → labels/themes；用 + 叠加。

ggplot2 需要 tidy data；宽表用 pivot_longer() 转长表（pivot_wider() 转回）。

常用：ggplot(cohort, aes(il6, crp, colour=severity)) + geom_point(alpha=0.3) + geom_smooth(method="lm", formula=y~x) + scale_x_log10() + scale_y_log10() + facet_wrap(~severity) + labs(...) + theme_minimal()。

其他 geom：geom_histogram()、geom_density()、geom_boxplot()、geom_jitter()、geom_bar(position="stack"/"dodge"/"fill")；after_stat(density) 让直方图与密度曲线共用 y 轴。


## aes 参数、颜色与保存   P44–54

aes() 内是变量映射；aes() 外是固定参数：geom_point(colour="darkblue") 正确，aes(colour="darkblue") 会把字符串当变量并生成图例。

图层顺序影响覆盖关系；geom_boxplot(outlier.shape=NA) + geom_jitter() 可避免离群点遮住抖动点。

配色：有序分组用 sequential（viridis），无序分组用 qualitative（Okabe–Ito）；避免 red-green 与 rainbow；检查灰度。

保存：base 用 png()/pdf()/svg() + dev.off()；ggplot2 用 ggsave(width, height, dpi)；线图用矢量 PDF/SVG，密集散点用 PNG/TIFF。

【易错】scale_x_log10() 先变换再做统计；aes() vs 参数；箱线图离群点是否保留要说明。


# W9 R Markdown（可重复报告）


## 为什么分享数据与分析代码？   P3–9

可复现、可检查、可协作、让未来的自己也能重跑；同事需要能看懂图、复现步骤、更新分析。

需要同时分享：raw/tidy 数据、变量说明与单位、分析代码、结果与解释；只发一张图或一个 Word 不够。


## Markdown 与 R Markdown   P10–18

Markup（标记语言）：给纯文本加结构；Markdown 用 #、**、-、[]()；HTML 用标签。

R Markdown 在 Markdown 中加入可执行代码块，可输出 HTML/Word/PDF；.Rmd 是源文件。

三部分：① YAML header（--- 包围，title/author/output）；② Markdown 正文（问题、方法、解释）；③ R code chunks（ {r name} ...  ）。


## 代码块、行内代码与选项   P19–27

行内代码： r nrow(analysis_data) ；Knit 时把计算结果插入句子。

echo=FALSE：运行、隐藏代码、显示输出；eval=FALSE：不运行、显示代码；include=FALSE：运行、但隐藏代码和输出。

图形选项：fig.width、fig.height、dpi、fig.path、fig.cap；普通无大括号代码块只是展示，不执行。


## Knit、Pandoc 与输出   P28–30

Knit：knitr 执行代码并收集输出；Pandoc 把文档转换成 HTML/Word/PDF；PDF 路线还需要 LaTeX（如 TinyTeX）。

Knit 通常从新的 R 会话开始；数据准备与 library() 要写在文档里。

其他：引用 bibliography、pandoc-crossref、bookdown；其他代码引擎（Python、SQL、Bash、Julia）；输出可导出 Word/PDF/HTML。


## 制作与排错   P31–39

RStudio：File → New File → R Markdown；填写 title/author，选择输出格式；保存到项目文件夹。

排错：检查 keep_md: true/keep_tex: true 是否生成 .md/.tex；检查路径与特殊符号；提交你已有的版本。

【易错】echo=FALSE 不会停止运行；include=FALSE 仍会运行；Knit 前检查工作目录。


# W10 Comparing Two Means Using Simulation（用模拟比较两个均值）


## 比较两个量时的三种设计   P3–7

两独立样本（independent samples）：如爱丁堡与海宁两地学生的幸福感评分。

两配对样本（paired samples）：同一批人 2024/25 与 2025/26 的咖啡满意度 → 取差值，当作一个样本。

单样本与一个数值比较：如 PFC 神经元平均活动与基线 4 Hz → 均值 − 4 与 0 比较。


## 我们真正比较的是什么？   P8–17

比较两个均值，或一个均值与一个数值（等价于均值 − 数值与 0 比较）。

统计上更关心效应量与“未来预测”：随机抽一个 A 比 B 更优的概率。


## 效应量 vs 统计显著   P18–31

效应量 effect size：不受样本量影响的差异大小；如 Cohen's d = (μ1 − μ2)/σ。

样本量 n 影响标准误 SEM = σ/√n：大效应可能因 n 小而不显著，小效应也可能因 n 大而显著。

【考点】区分“差异大”和“p 值小”；报告 effect size 与 CI，不只看 p。


## 为什么用模拟？   P32–39

数据不满足正态假设（如 uniform、exponential）、样本小、分布没有解析解、两个样本性质差异大、随机变量非 iid。

标准检验可能不合适；秩检验（rank-based）会丢失原有分布信息。

若分布可数学表达，可能有解析解，但求解析解未必值得；模拟更直接。


## 模拟的步骤与次数   P40–54

① 选随机变量（参数分布或经验分布）并估计参数；② 生成大量同规模样本（rnorm(N, mean(样本), sd(样本))、sample(经验分布, N)）；③ 计数事件（均值超过某值、两组均值差超过阈值）。

常用 10,000–100,000 次；次数越多 Monte Carlo 误差越小，但耗时间/内存；极小的 p 值需要更多模拟或特殊抽样。

【R】rnorm()、pnorm()、qnorm()、sample()、replicate()。


# W11 The t-test: How It Works（t 检验原理）


## 历史与直觉   P1–3

William Sealy Gosset 在 Guinness 啤酒厂工作；1908 年以笔名 “Student” 发表 → Student's t-distribution。

问题：两个值“不同”是什么意思？差异是否大于抽样波动能解释的范围？


## t 统计量的结构   P4–9

核心：t = 差异 / 不确定性；t = (x̄ − μ)/(s/√n)。

其中 x̄ 为样本均值，μ 为假设总体均值/参考值，s 为样本标准差，s/√n 为均值标准误。

【公式】t = (x̄ − μ)/(s/√n)；单样本 df = n − 1。


## t 分布与自由度   P7–15

t 分布：连续、对称、钟形；比正态分布尾部更重（小 df 时更明显）；只有一个参数 df（degrees of freedom）。

df 增大时 t 分布趋近标准正态分布；常见单样本/配对 df = n − 1；两独立样本等方差 df = n1 + n2 − 2。

临界值可查表，但现代用软件（qt()、t.test()）。


## Guinness 例子   P16–21

n=20，样本均值 494.8 ml，目标 500 ml，s=15.8。

t = (494.8 − 500)/(15.8/√20) ≈ −1.48，df=19；R 给出双尾 p ≈ 0.15；单尾 α=0.05 临界 t=1.729，|t| < 1.729 → 不拒绝 H0。

【考点】会代公式、找 df、比较临界值/看 p 值。


## t 检验的假设   P22–25

① 数据连续、随机抽样；② 样本（或总体）近似正态；③ 均值与标准误独立（通常近似成立）。

适合小样本（n < 100）且总体标准差未知。

非正态时：偏差小，t 检验稳健（robust）；偏差大，尝试变换（log、sqrt、inverse）；仍不正态则用模拟/非参数。


## R 与易错点   P21–22

【R】t.test(x, mu = VALUE)；结果包含 t、df、p 值、置信区间。

【易错】用 s 而不是 σ；df 不是 n；单尾/双尾临界值不同；p 值大 ≠ 证明 H0。


# W12 The t-test: Applications and Variants（t 检验的变体）


## 单尾 vs 双尾   P6–9

单尾（one-tailed）：只关注一个方向，如“是否少于 500 ml”或“A 是否大于 B”；H0 为“不大于/不小于”。

双尾（two-tailed）：关注两个方向，如“是否不等于 500 ml”或“A 是否不等于 B”；默认使用。

单尾必须有理论依据并在看数据前确定；同一 α 下单尾/双尾临界值不同。


## 单样本 vs 双样本   P10–12

单样本 t：比较样本均值与已知参考值 μ0：t = (x̄ − μ0)/(s/√n)，df = n − 1。

双样本 t：比较两组均值；有等方差（Student）与不等方差（Welch）两种公式。

【公式】等方差：t = (x̄1 − x̄2)/(sp√(1/n1 + 1/n2))，sp² = [(n1−1)s1²+(n2−1)s2²]/(n1+n2−2)，df = n1+n2−2。

【公式】Welch：t = (x̄1 − x̄2)/√(s1²/n1 + s2²/n2)，df 近似；R 默认 var.equal=FALSE 即 Welch。


## 双样本计算例子   P13–17

样本 1 = 4,6,8,10：均值 7，s=2.58；样本 2 = 1,5,3,4：均值 3.25，s=1.71。

Welch t = (7−3.25)/√(2.58²/4 + 1.71²/4) ≈ 2.42；等方差 df=6，α=0.05 双尾临界 t=2.45。

2.42 < 2.45 → 不拒绝 H0。


## 配对 vs 非配对   P18–20

配对（paired）：同一受试者在不同时间/条件下测量（如服药前后血压）；非配对（unpaired）：不同受试者。

配对 t 检验 = 对差值 d 做单样本 t 检验（μ=0）：t = d̄/(sd/√n)，df = n − 1。

配对设计消除个体间差异，通常比非配对更有功效；前提是差值近似正态。


## R 的 t.test() 参数   P21–22

t.test(x, y = NULL, alternative = c("two.sided","less","greater"), mu = 0, paired = FALSE, var.equal = FALSE, conf.level = 0.95)。

单样本：只给 x 与 mu；双样本：给 x、y；配对：paired=TRUE；Welch：var.equal=FALSE（默认）。


## 如何选择检验与检查假设   P23–32

步骤：写 H0/HA → 检查前提（独立、随机、正态；配对看差值；方差齐性）→ 单尾/双尾 → 单样本/双样本 → 配对/非配对。

方差齐性不满足 → Welch；正态性严重不满足 → 变换（log、sqrt、inverse）或非参数。


## 非参数替代   P33–38

非参数/分布无关检验：Wilcoxon signed-rank（配对/单样本）、Mann–Whitney U（非配对，即 WMW U-test）；R 都用 wilcox.test()。

基于秩 rank：Mann–Whitney 合并排序后比较秩和；Wilcoxon 对差值排序后比较正负秩和。

非参数检验功效较低，但对异常值稳健；它检验的是分布差异，不一定是均值差异。

【易错】配对/非配对选错；R 默认 Welch 不是 Student；单尾要有依据；非参数显著 ≠ 均值不同。


# W13 Planning a Data Analysis Pipeline（数据分析流程规划）


## 什么是数据分析流程？   Slide 2–6

pipeline：从数据获取、处理到交付分析结果的结构化过程；对数据驱动研究和复杂假设研究都重要。

好处：系统化、可记录、可复现、便于发现和纠正错误。


## OSEMN 框架   Slide 7–8

OSEMN：Obtain（获取）→ Scrub/Clean（清洗）→ Explore/Visualise（探索/可视化）→ Model（建模）→ iNterpret（解释）。

其他框架：CRISP-DM（数据挖掘）、SEMMA（商业导向）、Microsoft TDSP（团队协作）。


## Obtain——数据管理与隐私   Slide 9–11

数据要客观、尽量少损失、安全、有知情同意 informed consent、保护隐私、易于处理。

关注：谁可访问、保存多久、之后如何处理；涉及人类数据需 ethics approval；遵守 GDPR 等法规。

DMP（data management plan）：描述数据安全、共享、隐私与伦理流程；基金与伦理申请常要求。

anonymisation 与 de-identification 不同；完全匿名有时不可能（罕见疾病/人口特征），可用去标识化/假名化，把标识符分开保存。


## Scrub——缺失数据与变量类型   Slide 12–15

缺失数据原因：录入错误/typo、失访/dropout；处理：数据恢复、数据删失/生存分析、完整病例分析、固定值替代、多重插补 multiple imputation 等。

要说明理由，并做敏感性分析；不要随意删除或填 0。

数值 vs 类别：数值变量可转类别（肿瘤分级 Grade X/1/2/3/4、组织病理评分、四分位分组），会损失信息但便于分析。


## Explore——探索与可视化   Slide 16–18

先做 summary statistics、绘图、看图；图要便于修改。

栅格图 raster（PNG/JPEG/TIFF，像素）难精细编辑；矢量图 vector（SVG/PDF）可深度编辑；R 可用 svglite 输出 SVG。

发现异常图：字体不统一、列线过粗、空白/颜色难辨等；图要服务问题。


## Model/Interpret 与用合成数据测试流程   Slide 19–21

建模：t 检验、回归、机器学习、模型拟合；解释结果并联系研究问题。

synthetic data（合成数据）：在真实数据未到/不足时测试 pipeline；可注入缺失、异常值、拼写错误。

可检查：流程是否工作、匿名化/去标识化是否有效、能否检测真实差异、样本量与数据格式、运行时间。

【考点】合成数据只用于测试流程，不能替代真实证据。


## 开放科学、许可与日期陷阱   Slide 22–27, 33

open science：透明、可获取、可复用；挑战包括隐私、伦理、知识产权与许可 license。

没有许可证的代码默认受版权保护，别人不能随意使用；可用 choosealicense.com 选许可证（如 tidyverse 的宽松许可）。

日期陷阱：as.Date("01/01/25") 不加 format 可能解析成 0001-01-25；必须统一格式并核对。

【易错】匿名化 ≠ 去标识化；缺失值不能随意删/填；OSEMN 的顺序；开放科学 ≠ 无条件公开隐私数据。


# W14 Power Analysis in R（功效分析）


## 统计检验流程与例子   P1–7

流程：确定 H0/HA → 预处理、选检验 → 检查假设 → 计算检验统计量 → 与零分布比较 → 计算 p 值 → 推断。

例（losing-weight 数据）：两组 BMI（placebo vs drug），非配对 t 检验；H0: 两组差 = 0，HA: 差 ≠ 0。

结果：t = 1.856，df = 118，p = 0.0659（双尾），不显著。


## 从 t 分布计算 p 值与临界值   P8–11

pt(q=1.856, df=118, lower.tail=FALSE) 得单侧 0.033；双尾 p ≈ 2×0.033 = 0.066。

α=0.05 双尾临界 t≈1.98（df=118）；所以 t=1.856 未超过临界值。

临界值受 df 影响：qt(p=0.975, df=4:6/60)；df 越大临界值越接近 1.96。


## 第一类/第二类错误与 power   P12–18

H0 为真且不拒绝 = 真阴性（specificity）；H0 为真却拒绝 = 假阳性 Type I error（α）。

H0 为假且拒绝 = 真阳性（sensitivity/power）；H0 为假却不拒绝 = 假阴性 Type II error（β）。

【公式】power = 1 − β = P(拒绝 H0 | H0 为假)；即“差异真实存在时能检测到它的概率”。

用 z 近似：α=0.05 双尾拒绝域 |z|≥1.96；若 HA 分布以观测效应（如 1.856）为中心，power ≈ P(Z≥1.96 | mean=1.856) ≈ 0.459；0.8 常被视为“足够好”。


## 什么影响 power？   P19–22

① 检验阈值 α：阈值越严（α 越小），power 越低。

② 样本量 n：越大 power 越高，但收益递减、成本增加。

③ 效应量 effect size：差异越大，power 越高。


## 在 R 中做功效分析   P23–27

power.t.test(n, delta, sd, sig.level=0.05, power, type=c("two.sample","paired","one.sample"), alternative="two.sided")。

n 是每组样本量；n、delta、sd、power 中必须有一个设为 NULL，由其余参数求它。

其他：power.anova.test()、power.prop.test()；包 pwr、Superpower。

用途：研究前估计样本量；样本量受限时判断是否值得做；基金申请；post hoc/retrospective power 要非常谨慎。


## 效应量指标   P28–29

效应量 measures：量化差异/关联强度、不受样本量影响（检验统计量会随 n 变）。

常用：原始差值及 95% CI；Cohen's d = |μ1−μ2|/σ（0.2 小、0.5 中、0.8 大）；r²；点二列相关；Cohen's f（ANOVA）。

【易错】p 值不等于效应量；显著不等于效应大。


## 伪重复（Pseudoreplication）   P30–37

伪重复：把相关观测当作独立重复，人为夸大样本量。

例：两种表面涂层各取 1 片玻璃、每片拍 9 张照片——9 张照片不是 9 个独立样本，实际每个处理 N=1。

后果：自由度虚增、p 值过小、结论不可靠；避免：优化设计、正确报告样本量、用混合模型/考虑相关结构。

【考点】能识别伪重复并说明如何避免。


# W15 Preparing for the Open-Book Coding Challenge（开卷编程挑战备考）


## 考试概览（What is the coding challenge）   Slide 2–4

共 3 道题（不只是写代码），每题 25% → 75%；document everything in R Markdown 占 25% → 合计 100%。

总时长 3 小时；可上网（在中国允许访问的范围内）；但不可用手机、外部存储设备，也不可安装 app。

【考点】记住分值构成与“文档化也计分”，不要只写代码不写解释。


## 考试现场与提交（How will the exam look）   Slide 5

每人一台 Windows 电脑、两个显示器；考试材料在密码保护的压缩包中，密码在开考前公布。

提供 RMD template；需要改成自己的 roll number（见后）。

需要提交 PDF（最好）——包含答案与完整代码（除了可能去匿名化的内容）。

不许作弊；题目基于 lectures、practicals、problem sets；随时保存 RMD 与进度。


## 可用软件包（Packages available）   Slide 6

所有基础包；tidyverse（dplyr、ggplot2、tidyr、stringr、lubridate）；rmarkdown、knitr、tinytex。

所有任务仅用这些基础库即可完成；也可从 CRAN 安装包，但建议考前申请安装额外包。


## 允许与不允许（Allowed / Not allowed）   Slide 7

允许：从互联网安装外部包；访问 BB Learn 上的 ADS2 材料（每台电脑会加载 ZIP）；上网；携带打印或手写材料（手写更推荐）。

不允许：彼此交流（当面、聊天或任何方式）；使用手机或其他设备；使用从网络或 USB 下载的外部 app。


## 评分期望（What we expect and why）   Slide 9

能处理数据：导入、简要诊断、必要时清洗——数据清洗是未来工作的重要部分。

能画说明性图（illustrative plots）——第二年级应能恰当描述不同类型数据。

熟悉本学期主要分析方法（lectures、practicals、problem sets、solutions 中的内容）。

能写格式良好、易读的报告；英语不要求完美，但至少可读。


## 本学期主题清单（Topics studied）   Slide 10

R basics；probability basics and probability distributions；sampling and sampling distribution；hypothesis testing。

Data cleaning；data visualization；t-test and alternatives（包括 WMW U-test）；R Markdown；data analysis pipeline；power analysis。

【考点】考试题目会覆盖这些主题；可据此做考前清单。


## 找线索——题目要求你怎么做（Look for the clues!）   Slide 11–13

导入数据并清洗（去掉不一致之处，如果有）。

用图表回应研究问题（选择能回答问题的图）。

选择合适的统计检验，解释理由，写出正确的 H0/HA，并检查假设。

指出至少 N 种可改进/后续研究的方式；题目可能说“不需要做某事”“按某种方式做分析”。

Plots are not that unique：同一组数据可以有很多种画法；没有唯一正确图，但要选能回答问题的图，并警惕误导性坐标轴/图型。

注意题干中的“check your data carefully”“no need to do something”“do this analysis in a certain way”等提示。


## 提交文件命名（How to label your submission）   Slide 14

在 RMD template 的 title 中只写 roll number：xxxx.rmd；knitted report 同名（扩展名不同）。

YAML header：author: "WRITE YOUR ROLL NUMBER HERE" # Only 4 digits；output: pdf_document。

文档中任何地方都不要写姓名或学号（除 roll number 外）；避免去匿名化。


## 简单数据清洗操作（Simple data cleaning maneuvers）   Slide 15–16

查 NA；查重复；查看每列的值：table()、unique() 等。

如适用，转换为 wide format；合理时 arrange/merge 数据；让数据适合分析。

看到“Check your data carefully”就要警惕：可能需要清洗；不要直接分析和画图。


## 如何描述连续数据（How to describe continuous data）   Slide 17–18

自变量 categorical、数据 unpaired → boxplot；whisker plot（+SD/SE/CI/IQR）；strip chart。

自变量 categorical、数据 paired → 以上图 + 连接同一受试者的点；或画 difference 的直方图。

自变量 continuous、因变量 continuous → 2D scatter plot 或类似图；加趋势线（trend line）有帮助。

自变量 categorical → barchart；table（含百分比）；pie chart。

【考点】给出变量类型与配对/非配对，能选对描述图。


## 为什么写统计假设？   Slide 19

写 H0/HA 是为了证明你理解检验的原理，而不是机械套用“这种情况就用它”。

有些方法（如 bootstrapping）要求你真正理解在做什么；单侧/双侧用对时可能得到更好结果。


## 如何讨论结果（How to discuss results）   Slide 20

正式总结：统计量、p 值（但不能只有 p 值）、效应量估计、结论。

解释数据含义：为什么结果好/坏？研究有什么不足（除样本量外）？有没有没做的事？机制是否清楚？临床协变量是否纳入解释？

研究 power 够不够？如果不够，估计需要增加多少重复？power analysis 会让论证更有说服力。

不要写“回忆录”，要简洁（be reasonably succinct）。


## 如何准备开卷考试（How to prepare）   Slide 21

可以查任何东西，但不可能查所有东西；把代码、讲义、笔记放在容易找到的位置。

标记哪些代码有效、哪些无效；整理好数据整理（data-wrangling）操作。

制作手写“cheat sheet”：常用命令、统计检验及其假设、常见图。

给允许资源做书签（bookmark）；使用时记得引用（cite）；熟悉 Blackboard Learn 上的考试说明。


## 学会 Knit（Learn to knit!）   Slide 22

准备常用命令清单与 knitr 代码块选项；了解 R Markdown 与 LaTeX 的限制。

遇到问题：检查是否生成 .MD/.TEX（keep_md: true / keep_tex: true）；检查是否有奇怪符号并修正。

不要以 knit 失败为借口；提交你已有的 RMD/R/其他输出。


## W15 考点清单   Slide 23–24

【考点】考试分值：3 题 × 25% + R Markdown 文档 25%；3 小时；可用/禁用物品；提交 PDF 与 roll number 命名。

【考点】数据处理流程：导入→检查 NA/重复/每列取值→清洗→合适的图→选检验→写 H0/HA→检查假设→解释结果→指出不足与后续。

【考点】连续数据的图型选择表；开卷准备清单；Knit 常见问题与 keep_md/keep_tex。

【易错】只写代码不写文档；忘记保存；在文档中出现姓名/学号；使用手机/外部存储；忽视题干线索；不做假设检查。


# 附录 A：核心公式速查（Formula Sheet）


| 项目 | 公式 / 要点 |
| --- | --- |
| 均值标准误 SEM | SEM = σ/√n；用样本估计时 s/√n |
| 单样本 t | t = (x̄ − μ0)/(s/√n)，df = n − 1 |
| 两独立样本 t（等方差） | t = (x̄1 − x̄2)/(sp√(1/n1 + 1/n2))；sp² = [(n1−1)s1² + (n2−1)s2²]/(n1+n2−2)；df = n1+n2−2 |
| Welch t（不等方差） | t = (x̄1 − x̄2)/√(s1²/n1 + s2²/n2) |
| 配对 t | 对差值 d：t = d̄/(sd/√n)，df = n − 1 |
| Cohen's d | d = (μ1 − μ2)/σ；常以 pooled SD 估计；0.2/0.5/0.8 = 小/中/大 |
| 功效 | power = 1 − β = P(拒绝 H0 | H0 为假) |
| 正态经验法则 | μ±1σ ≈ 68%；μ±2σ ≈ 95%；μ±3σ ≈ 99.7% |
| 比例/均值标准误 | 比例 SE = √(p(1−p)/n)；均值 SE = s/√n |
| 95% CI（均值） | x̄ ± t*·SE（t* 由 df 与置信水平决定） |


# 附录 B：R 函数速查（R Functions）


| 用途 | 常用函数 / 参数 |
| --- | --- |
| 读数据/检查 | read.csv(); str(); dim(); head(); tail(); summary(); anyNA(); anyDuplicated() |
| 类型/转换 | class(); as.numeric(); as.character(); as.Date(); factor(); cut() |
| 随机/分布 | set.seed(); rnorm(); runif(); rgeom(); rexp(); pnorm(); qnorm(); pt(); qt() |
| 模拟/重复 | sample(); replicate(); sapply() |
| 数据整理 | dplyr: filter(); select(); mutate(); arrange(); group_by(); summarise(); tidyr: pivot_longer(); pivot_wider(); separate() |
| 字符串 | paste(); nchar(); strsplit(); toupper(); substring(); gsub(); grep(); gregexpr() |
| 绘图 base | plot(); hist(); boxplot(); stripchart(); abline(); lines(); points(); legend(); par(); png()/pdf()/svg(); dev.off() |
| 绘图 ggplot2 | ggplot(); aes(); geom_point(); geom_smooth(); geom_histogram(); geom_density(); geom_boxplot(); geom_jitter(); facet_wrap(); scale_x_log10(); labs(); theme_minimal(); ggsave() |
| 检验 | t.test(); wilcox.test(); power.t.test(); power.anova.test(); power.prop.test() |
| R Markdown | knitr::knit(); rmarkdown::render(); 代码块选项 echo/eval/include/fig.width/fig.height/dpi |


# 附录 C：专有名词中英对照（Glossary）


| 中文 | English |
| --- | --- |
| 数据 / 信息 | data / information |
| 定量 / 定性数据 | quantitative / qualitative data |
| 总体 / 样本 | population / sample |
| 参数 / 统计量（估计） | parameter / statistic (estimate) |
| 推断统计 | inferential statistics |
| 抽样误差 / 抽样偏差 | sampling error / sampling bias |
| 代表性样本 / 随机样本 | representative sample / random sample |
| 覆盖不足 / 无应答偏差 | undercoverage / non-response bias |
| 自愿应答偏差 / 选择偏差 | voluntary response bias / selection bias |
| 抽样分布 / 中心极限定理 | sampling distribution / Central Limit Theorem (CLT) |
| 均值标准误 / 标准差 | standard error of the mean (SEM) / standard deviation (SD) |
| 正态分布 / 经验法则 | normal distribution / 68–95–99.7 rule |
| 原假设 / 备择假设 | null hypothesis (H0) / alternative hypothesis (HA) |
| p 值 / 显著性水平 | p-value / significance level (α) |
| 第一类错误 / 第二类错误 | Type I error (α) / Type II error (β) |
| 统计功效 / 临界值 | statistical power (1−β) / critical value |
| 单尾 / 双尾检验 | one-tailed / two-tailed test |
| 拒绝 / 不拒绝 H0 | reject / fail to reject H0 |
| 原始数据 / 整洁数据 | raw data / tidy data |
| 宽格式 / 长格式 | wide format / long format |
| 缺失数据 / 插补 | missing data / imputation |
| 异常值 / 重复值 | outlier / duplicate |
| 数据清洗四步 | screen → diagnose → treat → document |
| 正则表达式 / 转义字符 | regular expression (regex) / escape character |
| 因子 / 水平 / 有序因子 | factor / levels / ordered factor |
| 数据可视化 / 图形语法 | data visualisation / grammar of graphics |
| 美学映射 / 几何对象 | aesthetic mapping (aes) / geom |
| 分面 / 标尺 / 透明度 | facet / scale / transparency (alpha) |
| 过度绘制 / 抖动 | overplotting / jitter |
| 箱线图 / 小提琴图 / 散点图 | boxplot / violin plot / scatter plot |
| 栅格图 / 矢量图 | raster graphic / vector graphic |
| 可重复报告 / 代码块 | reproducible report / code chunk |
| YAML 头 / 行内代码 | YAML header / inline code |
| Knit / Pandoc / knitr | Knit / Pandoc / knitr |
| 模拟 / 效应量 | simulation / effect size |
| 独立样本 / 配对样本 | independent samples / paired samples |
| t 分布 / 自由度 | Student's t-distribution / degrees of freedom (df) |
| 单样本 / 双样本 / 配对 t 检验 | one-sample / two-sample / paired t-test |
| Welch t 检验 / 方差齐性 | Welch's t-test / homogeneity of variance |
| 非参数检验 / 秩 | non-parametric test / rank |
| Wilcoxon 符号秩 / Mann–Whitney U | Wilcoxon signed-rank / Mann–Whitney U test |
| 数据分析流程 / OSEMN | data analysis pipeline / OSEMN |
| 匿名化 / 去标识化 | anonymisation / de-identification |
| 知情同意 / 伦理审批 | informed consent / ethics approval |
| 数据管理计划 / 合成数据 | data management plan (DMP) / synthetic data |
| 开放科学 / 许可证 | open science / licence (license) |
| 功效分析 / 伪重复 | power analysis / pseudoreplication |
| 非中心 t 分布 / 灵敏度 | noncentral t-distribution / sensitivity |


---

# FILE: 录音原始转写_带时间戳.txt

[00:00:00.080 - 00:00:11.080] ...and now it's good night to get ready for the exam, for the quote in German one.
[00:00:11.080 - 00:00:19.080] So this week we immediately dedicated to the preparation for the open book quote in German.
[00:00:19.080 - 00:00:33.640] Let's discuss what we need to prepare, and on Thursday you will go like a high ball in the white cube
[00:00:33.640 - 00:00:43.640] to arrive to the teaching laboratory, to the computer teaching laboratory in the building, the building 2D
[00:00:43.640 - 00:00:54.640] and where you will be able to sit, where you will be able to try the computer classroom.
[00:00:54.640 - 00:01:01.640] Try to answer one question and then we will discuss how you are supposed to answer this question
[00:01:01.640 - 00:01:04.640] according to our experience.
[00:01:04.640 - 00:01:07.640] Yes, today we will just make a brief discussion.
[00:01:07.640 - 00:01:13.870] Everything is very simple and very straightforward.
[00:01:13.870 - 00:01:15.870] You get three hours.
[00:01:15.870 - 00:01:20.870] In these three hours you get three problems, three questions.
[00:01:20.870 - 00:01:23.870] Each question has got 25 points.
[00:01:23.870 - 00:01:30.870] The rest are 25 points you can get for the formative.
[00:01:31.870 - 00:01:35.870] So absolutely nothing special, nothing difficult.
[00:01:35.870 - 00:01:41.870] The Internet will be open for anything that is allowed in China.
[00:01:41.870 - 00:01:49.870] So anything that is allowed beyond a great firewall is all yours.
[00:01:49.870 - 00:01:58.870] However, you are not allowed to use your phones, external storage devices, external apps to the computer,
[00:01:58.870 - 00:02:13.870] and you are not supposed to talk to each other, or in person, like using phones, messengers, social networks, or something like this.
[00:02:13.870 - 00:02:19.460] What you are going to receive?
[00:02:19.460 - 00:02:28.460] You are going to receive a computer with a Windows operating system.
[00:02:28.460 - 00:02:35.460] So if you work on Mac or on Linux, try to work on Windows.
[00:02:35.460 - 00:02:42.460] At least for the time when you need to survive the code challenge.
[00:02:42.460 - 00:02:50.460] Then this computer will have two monitors which will greatly improve your working experience.
[00:02:50.460 - 00:02:58.460] Then on this computer you will receive a password protect and see for a gift with the exam materials.
[00:02:58.460 - 00:03:04.460] So it will be available somewhere like on the desktop.
[00:03:04.460 - 00:03:14.830] So whenever you get to the computer classroom, the first thing you check is the presence of this, all of them are here.
[00:03:14.830 - 00:03:19.830] Then the password will be revealed just before the beginning of the exam.
[00:03:19.830 - 00:03:31.830] Inside the certificate you will get the actual materials and an R&D template that you are advised to use.
[00:03:31.830 - 00:03:37.830] In this template you need to change the file name to your own number.
[00:03:37.830 - 00:03:43.830] And you need to indicate your own number within the document.
[00:03:43.830 - 00:03:47.830] So you need to write your own number twice.
[00:03:47.830 - 00:03:59.830] It is done to ensure that you will be able to find out who submitted this one.
[00:03:59.830 - 00:04:13.830] Because it was not absolutely uncommon for some people to submit their exam papers without writing who they actually are.
[00:04:13.830 - 00:04:21.830] Which created a lot of problems for the heart disease.
[00:04:21.830 - 00:04:26.830] Because we somehow need to regard to understand who actually submitted this one.
[00:04:26.830 - 00:04:31.830] Please don't do this kind of thing. Don't create these problems.
[00:04:31.830 - 00:04:37.830] What you need to submit? You need to submit a file in your answer.
[00:04:37.830 - 00:04:40.830] And the complete certificate code.
[00:04:40.830 - 00:04:55.830] Except everything that can de-anonymize you means you must not provide your name or anything that can uncover your identity in any possible way.
[00:04:55.830 - 00:05:00.830] You must provide your own number. That's it. Don't do what it is.
[00:05:03.210 - 00:05:06.210] What you need to provide is a PDF file.
[00:05:06.210 - 00:05:13.120] That all means about the question.
[00:05:13.120 - 00:05:22.120] You need to see if you are using R&D or R&D.
[00:05:22.120 - 00:05:25.120] So you need to go and see the total time in the solution.
[00:05:25.120 - 00:05:37.390] Only without the code.
[00:05:37.390 - 00:05:39.390] Only with the F file.
[00:05:39.390 - 00:05:43.600] Only with the F file.
[00:05:43.600 - 00:05:48.480] The F file.
[00:05:48.480 - 00:05:51.480] Code will be decided with the F file.
[00:05:51.480 - 00:05:55.480] You create an R&D. You write your code.
[00:05:55.480 - 00:06:00.480] You basically give your code. You press the key button in R&D.
[00:06:00.480 - 00:06:06.480] It converts your PDF file into your R&D file to the PDF file.
[00:06:06.480 - 00:06:13.480] In this video we will have your code and your results of this code.
[00:06:13.480 - 00:06:18.480] And your interpretation of this analysis.
[00:06:18.480 - 00:06:20.480] Please submit this.
[00:06:20.480 - 00:06:28.480] No cheating. As I said, no talks to each other. No talk to other people.
[00:06:28.480 - 00:06:30.480] People.
[00:06:30.480 - 00:06:34.480] Using social networks, messengers, websites, anything.
[00:06:34.480 - 00:06:42.480] The tasks are based on the course materials, lectures, practicals, problem sets.
[00:06:43.480 - 00:06:48.480] Which means that problem sets are actually highly recommended to solve.
[00:06:48.480 - 00:06:52.480] Practicals are highly recommended to solve too.
[00:06:52.480 - 00:06:57.480] Lectures are highly recommended to check carefully.
[00:06:57.480 - 00:07:02.480] Not to say that I push you to do this, it's up to you.
[00:07:02.480 - 00:07:06.480] You are big fellas, already over 18 I guess.
[00:07:06.480 - 00:07:14.480] So that's why it is up to you whether you read these materials, practicals, problem sets and lectures.
[00:07:14.480 - 00:07:18.480] But it is highly recommended to review them.
[00:07:18.480 - 00:07:23.480] And again, submit your PDF file.
[00:07:23.480 - 00:07:29.480] But when you work with an R&D file, save this R&D file.
[00:07:29.480 - 00:07:33.480] This R&D file will be in that R&D.
[00:07:33.480 - 00:07:38.480] Save this R&D file somewhere on the computer.
[00:07:38.480 - 00:07:44.480] Save it somewhere or make a local copy somewhere.
[00:07:44.480 - 00:07:48.480] Where it is up to you, but it must be somewhere.
[00:07:48.480 - 00:07:57.480] I have, from turn to turn, there is always a person, or even several persons,
[00:07:57.480 - 00:08:03.480] who don't do this and went in the end of the exam.
[00:08:03.480 - 00:08:13.480] They suddenly say, oh, teacher, I am going to save my file and take some kind of RStudio crash or something crash
[00:08:13.480 - 00:08:17.480] and now I can't do anything.
[00:08:17.480 - 00:08:20.480] So what should I do with this?
[00:08:20.480 - 00:08:26.480] You said you kept the R&D file in the temporary file.
[00:08:26.480 - 00:08:29.480] You didn't save it on the car drive.
[00:08:29.480 - 00:08:34.480] Now it is something with no function.
[00:08:34.480 - 00:08:38.480] Now there is a problem you have to cover your exam materials.
[00:08:38.480 - 00:08:40.480] So what should I do?
[00:08:40.480 - 00:08:47.430] So if you use either of that, and you know that you don't want this to happen with you.
[00:08:47.430 - 00:08:49.430] Do you want this to happen with you?
[00:08:49.430 - 00:08:53.430] Like fail lose your R&D file?
[00:08:53.430 - 00:08:54.430] No.
[00:08:54.430 - 00:09:01.430] Do you want to use R&D file by some mistake or some software crash?
[00:09:01.430 - 00:09:03.430] Do you want to leave it?
[00:09:03.430 - 00:09:04.430] No.
[00:09:04.430 - 00:09:05.430] You don't.
[00:09:05.430 - 00:09:06.430] You don't.
[00:09:06.430 - 00:09:12.430] So please save your R&D file somewhere on your computer before it starts crashing.
[00:09:12.430 - 00:09:14.430] Okay?
[00:09:14.430 - 00:09:16.430] All right.
[00:09:16.430 - 00:09:18.430] Working almost again.
[00:09:18.430 - 00:09:21.430] You get RStudio and R.
[00:09:21.430 - 00:09:26.430] I'm not sure whether it's going to be in the latest version,
[00:09:26.430 - 00:09:31.430] but it is still quite usually absolutely fine
[00:09:31.430 - 00:09:39.430] because the newest versions quite often may have problems with some features unavailable.
[00:09:39.430 - 00:09:40.430] Right?
[00:09:40.430 - 00:09:45.430] So if we use not the newest version but not the old one,
[00:09:45.430 - 00:09:50.430] then it is a good tune and then you will have a chance that everything will work fine.
[00:09:50.430 - 00:09:56.430] These are both of the basic packages that were slightly worse, armored down,
[00:09:56.430 - 00:09:59.430] neater and dry attacks.
[00:09:59.430 - 00:10:07.430] So it is perfectly enough to solve all of the questions.
[00:10:07.430 - 00:10:11.430] If you feel uncomfortable with the basic packages,
[00:10:11.430 - 00:10:14.430] you can install them definitely.
[00:10:14.430 - 00:10:16.430] This one should be working.
[00:10:16.430 - 00:10:28.430] If you try to tell something to squeeze it, then it is up to you.
[00:10:28.430 - 00:10:32.430] If you have anything you would like to have as well,
[00:10:32.430 - 00:10:35.430] before the exam, please.
[00:10:35.430 - 00:10:41.430] The exam is scheduled for the details January and by the end of this week.
[00:10:41.430 - 00:10:47.670] I'm going to show you how it works.
[00:10:47.670 - 00:10:50.670] Well, before the new year,
[00:10:50.670 - 00:10:55.670] you will definitely be able to ask me to install some additional packages
[00:10:55.670 - 00:10:58.670] on all of the computers.
[00:10:58.670 - 00:11:01.670] I think after the new year,
[00:11:01.670 - 00:11:04.670] everyone is going to like,
[00:11:04.670 - 00:11:08.670] there are very few chances that people that I will be able to install them.
[00:11:08.670 - 00:11:10.670] And finally,
[00:11:10.670 - 00:11:18.670] the computer has an engineer that will need to set up everything.
[00:11:18.670 - 00:11:20.670] Well, it's like,
[00:11:20.670 - 00:11:24.670] if we take time and I will need to rely on my plans and their plans,
[00:11:24.670 - 00:11:30.670] which may not be practical anymore.
[00:11:30.670 - 00:11:40.150] In any case, the basic packages that are installed are perfectly enough.
[00:11:40.150 - 00:11:44.150] What is allowed is access.
[00:11:44.150 - 00:11:47.150] The internet access, like you'll learn,
[00:11:47.150 - 00:11:49.150] install external packages,
[00:11:49.150 - 00:11:53.150] bring your friends that are hard-written with you.
[00:11:53.150 - 00:11:56.150] What is not allowed, use your phone,
[00:11:56.150 - 00:12:03.150] use your child's use forms,
[00:12:03.150 - 00:12:09.150] and then it should be fine.
[00:12:09.150 - 00:12:15.150] The media person uses external apps on the provided computer.
[00:12:15.150 - 00:12:17.150] That's what I'm talking about.
[00:12:17.150 - 00:12:20.430] Any questions?
[00:12:23.790 - 00:12:28.790] But all the internet that is legally available to China is audience.
[00:12:28.790 - 00:12:33.480] Mainland China.
[00:12:33.480 - 00:12:38.710] Any questions?
[00:12:38.710 - 00:12:46.780] I see no questions available, right?
[00:12:46.780 - 00:12:54.240] And we'll know about the exam questions.
[00:12:54.240 - 00:13:03.260] So what do we expect you to know and what do we expect you to be able to do?
[00:13:03.260 - 00:13:10.230] We have spent a couple of weeks in this semester,
[00:13:10.230 - 00:13:14.230] like several weeks, learning how to handle data,
[00:13:14.230 - 00:13:16.230] how to perform data cleaning.
[00:13:16.230 - 00:13:20.230] You definitely must be able to import data into R,
[00:13:20.230 - 00:13:26.230] don't dare to come and say that read.csv doesn't work.
[00:13:26.230 - 00:13:30.230] This question doesn't count.
[00:13:30.230 - 00:13:34.230] For operation, I will try to answer that.
[00:13:34.230 - 00:13:39.230] I see that you somehow write the code.
[00:13:39.230 - 00:13:42.230] You don't put the correct syntax.
[00:13:42.230 - 00:13:45.230] Well, that's not my problem.
[00:13:45.230 - 00:13:49.640] But if the function doesn't work,
[00:13:49.640 - 00:13:52.640] it works somehow because it doesn't work.
[00:13:52.640 - 00:13:56.640] It doesn't work because you don't write the correct syntax.
[00:13:56.640 - 00:13:59.640] Well, it is your problem, okay?
[00:13:59.640 - 00:14:02.640] But I don't think it is going to happen.
[00:14:02.640 - 00:14:04.640] What else?
[00:14:04.640 - 00:14:07.640] You are able to perform data diagonals,
[00:14:07.640 - 00:14:09.640] you're able to perform data cleaning
[00:14:09.640 - 00:14:13.640] because you have spent several weeks on these two issues.
[00:14:13.640 - 00:14:17.640] Then we were able to create illustrative plots
[00:14:17.640 - 00:14:20.640] using basic graphics on ggplot2.
[00:14:20.640 - 00:14:24.640] Either way comes exactly the same way.
[00:14:24.640 - 00:14:30.640] Either approach will be marked in exactly the same way
[00:14:30.640 - 00:14:33.640] based on that one.
[00:14:33.640 - 00:14:39.780] You are familiar with the main canonical approaches
[00:14:39.780 - 00:14:42.780] used during this semester.
[00:14:42.780 - 00:14:46.780] What did we study this semester?
[00:14:46.780 - 00:14:48.780] What did we study this semester?
[00:14:48.780 - 00:14:51.780] What did we study this semester?
[00:14:51.780 - 00:14:55.670] Okay.
[00:14:55.670 - 00:14:59.670] P-test, except for P-test, what else did we learn?
[00:14:59.670 - 00:15:20.980] You tell me what like, don't read from the,
[00:15:20.980 - 00:15:23.980] don't read, just explain your own words.
[00:15:23.980 - 00:15:26.980] What did you, what did you learn from the,
[00:15:26.980 - 00:15:37.390] that's one of the basic things.
[00:15:37.390 - 00:15:42.240] Okay, what else?
[00:15:42.240 - 00:16:02.880] Okay, okay, we teach tests.
[00:16:02.880 - 00:16:05.880] P-test, except for P-test.
[00:16:05.880 - 00:16:14.950] P-test, except for P-test.
[00:16:14.950 - 00:16:15.950] What else?
[00:16:15.950 - 00:16:23.550] All power analysis is good.
[00:16:23.550 - 00:16:25.930] What else?
[00:16:25.930 - 00:16:27.930] What else did you learn during this semester?
[00:16:27.930 - 00:16:29.930] What, what part of the P-test
[00:16:29.930 - 00:16:31.930] did you learn during this semester?
[00:16:31.930 - 00:16:39.000] Somehow you forgot, you forget to mention
[00:16:39.000 - 00:16:42.000] one person, one week in the test,
[00:16:42.000 - 00:16:44.000] which is a P-test, an hour,
[00:16:44.000 - 00:16:47.000] or an hour, or a month, or a month, or a month,
[00:16:47.000 - 00:16:49.000] a month, right?
[00:16:49.000 - 00:16:52.000] Also in the very beginning of the course,
[00:16:52.000 - 00:16:55.000] whether you remember it or not,
[00:16:55.000 - 00:16:58.000] you have the basic statistical,
[00:16:58.000 - 00:17:01.000] basic probability calculations, right?
[00:17:01.000 - 00:17:03.310] Right?
[00:17:03.310 - 00:17:08.820] Then maybe quite useful during that exam.
[00:17:08.820 - 00:17:12.820] That's why you review from the very beginning,
[00:17:12.820 - 00:17:15.820] and if there are basic probability laws,
[00:17:15.820 - 00:17:18.820] like different probability distribution,
[00:17:18.820 - 00:17:20.820] like binomial probability,
[00:17:20.820 - 00:17:22.820] some other probabilities,
[00:17:22.820 - 00:17:26.820] they will be very, very useful.
[00:17:26.820 - 00:17:28.820] Are you ready?
[00:17:28.820 - 00:17:31.820] Because we have learned that,
[00:17:31.820 - 00:17:38.700] for sure we have learned the binomial probability, okay?
[00:17:38.700 - 00:17:43.700] Certainly they want to be able to solve it.
[00:17:43.700 - 00:17:47.700] Also there may be questions regarding higher than normal.
[00:17:47.700 - 00:17:48.700] I think you're ready.
[00:17:48.700 - 00:17:55.520] Also there may be questions about some other similar
[00:17:55.520 - 00:18:04.700] probability distributions.
[00:18:04.700 - 00:18:14.560] By the way, also you want to be able to perform
[00:18:14.560 - 00:18:19.030] basic probability calculations.
[00:18:19.030 - 00:18:23.030] Then, if you're also reasonably familiar with
[00:18:23.030 - 00:18:26.030] the armored town, you understand how it works.
[00:18:26.030 - 00:18:29.030] You can divide armored town documents,
[00:18:29.030 - 00:18:33.030] and you can also write in a reasonable,
[00:18:33.030 - 00:18:35.030] a reasonable level of theory.
[00:18:35.030 - 00:18:42.970] Or at least you can understand what the reasonable level
[00:18:42.970 - 00:18:45.970] of English is, okay?
[00:18:45.970 - 00:18:53.310] So again, this is what we started.
[00:18:53.310 - 00:18:56.310] Basics, the power of relativity, basics,
[00:18:56.310 - 00:18:59.310] sampling, and what we discussed,
[00:18:59.310 - 00:19:01.310] data feed, immunization,
[00:19:01.310 - 00:19:04.310] the test of the 70s, armored town data,
[00:19:04.310 - 00:19:07.310] and the pipeline, and power of evidence.
[00:19:07.310 - 00:19:10.310] So you will understand, you have at least the basic idea
[00:19:10.310 - 00:19:13.310] behind each of these questions.
[00:19:13.310 - 00:19:18.840] If you don't come to the understanding,
[00:19:18.840 - 00:19:21.840] if you feel that there are some gaps in these topics,
[00:19:21.840 - 00:19:25.840] then there are a couple of things available.
[00:19:25.840 - 00:19:28.840] We need to solve these problems.
[00:19:28.840 - 00:19:31.840] There are rules, new rules, efforts,
[00:19:31.840 - 00:19:33.840] large number of problems,
[00:19:33.840 - 00:19:36.840] and of course there are teachers available
[00:19:36.840 - 00:19:38.840] that you can ask them.
[00:19:38.840 - 00:19:41.840] Maybe we will give you something valuable.
[00:19:42.840 - 00:19:46.840] I think, okay, questions, suggestions.
[00:19:46.840 - 00:20:08.910] Well, that's a neat question.
[00:20:08.910 - 00:20:12.910] Before we discuss how to divide armored town documents,
[00:20:12.910 - 00:20:15.910] here are things about making laws.
[00:20:15.910 - 00:20:21.910] You can say, you can argue that making laws is what we call it,
[00:20:21.910 - 00:20:24.910] is art, right?
[00:20:24.910 - 00:20:26.910] Isn't art.
[00:20:26.910 - 00:20:28.910] And they are very unique.
[00:20:29.910 - 00:20:33.910] Let's consider a question that we obtained
[00:20:33.910 - 00:20:40.910] that you tried to solve during the data visualization week.
[00:20:40.910 - 00:20:45.910] But we used the diamond dataset, right?
[00:20:45.910 - 00:20:49.910] Let's say we wanted to, again,
[00:20:49.910 - 00:20:54.910] we wanted to analyze the distribution of diamonds,
[00:20:54.910 - 00:20:58.910] the price of the diamond based on the chart for the floor
[00:20:58.910 - 00:21:01.910] on the side of the diamond.
[00:21:01.910 - 00:21:04.910] I have prepared a few of these laws,
[00:21:04.910 - 00:21:06.910] but there are a few reasons of the two laws.
[00:21:06.910 - 00:21:08.910] Would you be analyzed?
[00:21:08.910 - 00:21:14.580] In your opinion, is there any law that these reasons
[00:21:14.580 - 00:21:17.580] have answered the question that describes
[00:21:17.580 - 00:21:20.580] the dependency and pricing of the diamonds
[00:21:20.580 - 00:21:23.580] based on their size and the chart form?
[00:21:23.580 - 00:21:25.580] Is there any law that is good?
[00:21:25.580 - 00:21:35.000] What on earth is semi-decently good, right?
[00:21:35.000 - 00:21:38.000] Semi-decently because they gave the price,
[00:21:38.000 - 00:21:41.000] why is this law not good?
[00:21:41.000 - 00:21:46.660] In your opinion.
[00:21:46.660 - 00:22:01.050] The color choices are, let's say, not very good, right?
[00:22:01.050 - 00:22:05.050] The colors here are definitely extremely unusual.
[00:22:05.050 - 00:22:11.050] Seriously, can you see this bright blue color dots?
[00:22:11.050 - 00:22:13.050] No, I can't see.
[00:22:13.050 - 00:22:15.050] They are definitely available,
[00:22:15.050 - 00:22:18.050] but they are definitely very difficult to find
[00:22:18.050 - 00:22:22.050] anywhere on this, anywhere here.
[00:22:22.050 - 00:22:28.050] What on the top left floor is just pointless, right?
[00:22:28.050 - 00:22:30.050] So this is definitely a pointless quote
[00:22:30.050 - 00:22:33.050] that doesn't answer any question.
[00:22:33.050 - 00:22:37.050] The top right plot answers the, like,
[00:22:37.050 - 00:22:41.050] describes the dependence of diamonds on their size
[00:22:41.050 - 00:22:45.050] but doesn't answer anything about the cut quality, right?
[00:22:45.050 - 00:22:49.050] So that's why this plot would be marked
[00:22:49.050 - 00:22:53.050] with just, like, as little as possible.
[00:22:53.050 - 00:22:56.050] The top right plot would be marked,
[00:22:56.050 - 00:22:59.050] you know, it will get some support,
[00:22:59.050 - 00:23:01.050] but not very high score.
[00:23:01.050 - 00:23:04.050] The bottom left plot can get some score,
[00:23:04.050 - 00:23:07.050] but no far-notified score.
[00:23:07.050 - 00:23:12.050] The bottom right plot would also not get very high score
[00:23:12.050 - 00:23:16.050] because both of this plot is not bad.
[00:23:16.050 - 00:23:21.050] It is a, it is an aggressive, reasonably good format
[00:23:21.050 - 00:23:27.950] of the plot, but it doesn't describe, like,
[00:23:27.950 - 00:23:29.950] it answers the question.
[00:23:29.950 - 00:23:34.950] It doesn't describe the dependence of the diamonds
[00:23:34.950 - 00:23:37.950] based on the cut quality, but it doesn't,
[00:23:37.950 - 00:23:41.950] it doesn't describe the dependence
[00:23:41.950 - 00:23:46.950] of the price of the diamonds based on their size.
[00:23:46.950 - 00:23:49.950] So this plot fails to answer the question
[00:23:49.950 - 00:23:52.950] that we're asking, right?
[00:23:52.950 - 00:23:55.950] At the same time, we argue that
[00:23:55.950 - 00:23:58.950] these plots can't answer the question, right?
[00:23:58.950 - 00:24:01.950] So you can see that it describes, like,
[00:24:01.950 - 00:24:04.950] the plot on the left side describes the dependence
[00:24:04.950 - 00:24:08.950] of the diamonds based on their cut quality.
[00:24:08.950 - 00:24:13.950] And the same is true for the plot on the right side.
[00:24:13.950 - 00:24:18.950] So you never really disagree about the format
[00:24:18.950 - 00:24:22.950] that maybe the crowd choices are not the best.
[00:24:22.950 - 00:24:27.950] Maybe it would make more sense to have somehow
[00:24:27.950 - 00:24:30.950] to make the labels bigger,
[00:24:30.950 - 00:24:33.950] but these are all in details, right?
[00:24:33.950 - 00:24:36.950] These are important, but they are still details.
[00:24:36.950 - 00:24:39.950] During the exam, we usually don't mark
[00:24:39.950 - 00:24:45.970] where a goal for making, well,
[00:24:45.970 - 00:24:49.970] if the plot is not polished.
[00:24:49.970 - 00:24:53.970] But definitely, such labels are clear.
[00:24:53.970 - 00:24:58.970] Well, these kinds of labels, they definitely
[00:24:58.970 - 00:25:02.970] will reduce your marks.
[00:25:02.970 - 00:25:06.970] So they may reduce the mark.
[00:25:06.970 - 00:25:14.940] So as you can see, good plots or bad plots,
[00:25:14.940 - 00:25:18.940] they are unique, of course,
[00:25:19.940 - 00:25:21.940] but not that unique.
[00:25:21.940 - 00:25:24.940] Because if the plot fails to answer the question,
[00:25:24.940 - 00:25:27.940] it is not the best moment, right?
[00:25:27.940 - 00:25:29.940] When you are asked,
[00:25:29.940 - 00:25:37.920] you need to read the question carefully.
[00:25:37.920 - 00:25:40.920] You need to read the question carefully.
[00:25:40.920 - 00:25:44.920] If you are asked to do something,
[00:25:44.920 - 00:25:48.920] you solve the task as you are.
[00:25:48.920 - 00:25:52.920] If you solve the task as you are asked,
[00:25:52.920 - 00:25:55.920] if you are asked to not do something,
[00:25:55.920 - 00:25:58.920] don't solve the task in the way that is mentioned.
[00:25:58.920 - 00:26:01.920] Find some other way, okay?
[00:26:01.920 - 00:26:08.920] Even a side that you need to use
[00:26:08.920 - 00:26:12.920] simulations to solve a particular question.
[00:26:12.920 - 00:26:14.920] What do you think is going to happen
[00:26:14.920 - 00:26:19.920] if you use a statistical test instead?
[00:26:19.920 - 00:26:24.920] Yeah, if you are explicitly asked to use simulations.
[00:26:24.920 - 00:26:36.340] You can get a deep value that is more accurate,
[00:26:36.340 - 00:26:38.340] but you are explicitly,
[00:26:38.340 - 00:26:42.340] imagine that you are explicitly asked to use simulations
[00:26:42.340 - 00:26:45.340] and you use a statistical test instead.
[00:26:45.340 - 00:26:48.340] Do you solve this question in this way?
[00:26:48.340 - 00:26:49.340] No.
[00:26:49.340 - 00:26:50.340] No.
[00:26:50.340 - 00:26:53.340] You don't answer the question.
[00:26:53.340 - 00:26:57.340] So that's why your score may be reduced.
[00:26:57.340 - 00:26:59.340] If you are asked,
[00:26:59.340 - 00:27:02.340] it doesn't mean that your solution is wrong.
[00:27:02.340 - 00:27:06.340] It is not what we want you to do.
[00:27:06.340 - 00:27:09.340] So please give your ask to do something,
[00:27:09.340 - 00:27:11.340] do something, do it, okay?
[00:27:11.340 - 00:27:14.340] If you are asked to not use a particular method,
[00:27:14.340 - 00:27:16.340] don't use this method.
[00:27:16.340 - 00:27:17.340] Try something else.
[00:27:17.340 - 00:27:19.340] Maybe you are asked,
[00:27:19.340 - 00:27:22.340] so maybe we expect you to use something
[00:27:22.340 - 00:27:24.340] and to do something else.
[00:27:24.340 - 00:27:28.340] Maybe we want to test some other skills of yours, okay?
[00:27:28.340 - 00:27:33.200] If you are asked something like this
[00:27:33.200 - 00:27:39.200] and possible ways in which the study could be improved,
[00:27:39.200 - 00:27:42.200] what do you need to do in this case?
[00:27:42.200 - 00:27:49.000] Right and possible ways?
[00:27:49.000 - 00:27:52.000] How is it possible to improve the study?
[00:27:52.000 - 00:27:59.310] Write at least that many possible ways.
[00:27:59.310 - 00:28:01.310] But in any case,
[00:28:01.310 - 00:28:05.310] don't try to write something that doesn't increase the sample size
[00:28:05.310 - 00:28:10.310] because in this case you will be asked to explain
[00:28:10.310 - 00:28:12.310] why you want to increase the sample size.
[00:28:12.310 - 00:28:17.310] So you will need to provide proper power analysis, etc.
[00:28:17.310 - 00:28:21.310] And how much you want to increase the sample size.
[00:28:21.310 - 00:28:23.310] Try to be slightly free.
[00:28:23.310 - 00:28:25.310] This is for more computing.
[00:28:25.310 - 00:28:27.310] If you are asked,
[00:28:27.310 - 00:28:30.310] choose the appropriate season to test and explain
[00:28:30.310 - 00:28:32.310] the choice, blah, blah, blah, blah,
[00:28:32.310 - 00:28:34.310] check the sum, just for the test.
[00:28:34.310 - 00:28:37.310] What are you going to write in this case?
[00:28:37.310 - 00:28:40.980] In the answer.
[00:28:40.980 - 00:28:57.730] Let's imagine that you get,
[00:28:57.730 - 00:29:00.730] in the question, something is faster doing this.
[00:29:00.730 - 00:29:03.730] Choose the appropriate season to test
[00:29:03.730 - 00:29:05.730] and explain the choice,
[00:29:05.730 - 00:29:08.730] what are you going to do in this case?
[00:29:08.730 - 00:29:22.380] Maybe that's how you say,
[00:29:22.380 - 00:29:29.100] well, maybe if you keep it in order,
[00:29:29.100 - 00:29:32.100] we need to hire AI.
[00:29:32.100 - 00:29:36.820] Okay, what do you think?
[00:29:36.820 - 00:29:40.820] What are you going to do if you get a passage like this?
[00:29:40.820 - 00:29:43.820] Choose the appropriate season to test,
[00:29:43.820 - 00:29:46.820] formulate, what is this, blah, blah, blah,
[00:29:46.820 - 00:29:49.820] what are you going to do except for throwing it to AI?
[00:29:52.940 - 00:29:55.940] What do you think we want you to do in this case,
[00:29:55.940 - 00:29:59.940] or AI, or what do we want AI to do in this case?
[00:29:59.940 - 00:30:16.100] We want you to explain why you chose to write,
[00:30:16.100 - 00:30:18.100] we want you to write which test you choose,
[00:30:18.100 - 00:30:20.100] why you think this test is appropriate,
[00:30:20.100 - 00:30:23.100] formulate, let me formulate this,
[00:30:23.100 - 00:30:25.100] what is this, explicitly,
[00:30:25.100 - 00:30:28.100] and you check the assumptions for this test.
[00:30:28.100 - 00:30:32.100] Very explicitly, but not too long.
[00:30:33.100 - 00:30:37.100] So, again, to read how people say,
[00:30:37.100 - 00:30:39.100] read this manual, right?
[00:30:39.100 - 00:30:42.100] So, read this worksheet, okay?
[00:30:42.100 - 00:30:46.630] Here.
[00:30:46.630 - 00:30:50.940] Any questions?
[00:30:50.940 - 00:30:52.940] Questions, suggestions?
[00:30:52.940 - 00:30:54.940] Do you have any questions?
[00:30:54.940 - 00:31:04.190] Yes?
[00:31:04.190 - 00:31:09.730] Yes, please.
[00:31:09.730 - 00:31:11.730] But even just explicitly,
[00:31:11.730 - 00:31:15.730] you need to do something in a certain way.
[00:31:15.730 - 00:31:17.730] If you do it, as I told you, to your classmate,
[00:31:17.730 - 00:31:19.730] if you do it in some other way,
[00:31:19.730 - 00:31:21.730] you will be marked less,
[00:31:21.730 - 00:31:24.730] because you have been explicitly asked to do something
[00:31:24.730 - 00:31:25.730] in a certain way,
[00:31:25.730 - 00:31:27.730] or to not use a particular method
[00:31:27.730 - 00:31:29.730] and use something else instead.
[00:31:29.730 - 00:31:32.730] So, if you do it in the other way around,
[00:31:32.730 - 00:31:33.730] if you do something,
[00:31:33.730 - 00:31:35.730] if you don't do what we asked you,
[00:31:35.730 - 00:31:39.730] or if you do something that you didn't ask me to do,
[00:31:39.730 - 00:31:42.730] then you will be marked less,
[00:31:42.730 - 00:31:47.730] because there is a clear request.
[00:31:47.730 - 00:31:50.730] Do this analysis in this way,
[00:31:50.730 - 00:31:53.730] or don't use a particular method.
[00:31:53.730 - 00:31:59.550] So, please, read the worksheet here.
[00:31:59.550 - 00:32:15.100] Better to, better to, better to.
[00:32:15.100 - 00:32:17.100] Safer.
[00:32:17.100 - 00:32:18.100] After all, right now,
[00:32:18.100 - 00:32:22.100] read and write is one that has problems anyway.
[00:32:22.100 - 00:32:24.860] All right.
[00:32:24.860 - 00:32:27.860] RMD to RMD file.
[00:32:27.860 - 00:32:32.860] Please, write your role number only.
[00:32:32.860 - 00:32:37.940] Please, make sure that your file looks like
[00:32:37.940 - 00:32:39.940] your role number.
[00:32:39.940 - 00:32:43.940] It must be your role number.
[00:32:43.940 - 00:32:45.940] Okay?
[00:32:45.940 - 00:32:49.940] In the title of your file,
[00:32:49.940 - 00:32:51.940] you need to change.
[00:32:51.940 - 00:32:55.940] You need to write your role number
[00:32:55.940 - 00:32:56.940] and finish with RMD.
[00:32:56.940 - 00:32:57.940] That's it.
[00:32:57.940 - 00:32:58.940] That's it.
[00:32:58.940 - 00:32:59.940] Nothing else.
[00:32:59.940 - 00:33:12.140] Whatever.
[00:33:12.140 - 00:33:13.140] Title, whatever.
[00:33:13.140 - 00:33:15.140] You can change this,
[00:33:15.140 - 00:33:17.140] but what do you write here?
[00:33:17.140 - 00:33:22.760] What should you write in this slide?
[00:33:22.760 - 00:33:32.010] What do you write in the author field of the header?
[00:33:32.010 - 00:33:35.950] Exactly.
[00:33:35.950 - 00:33:36.950] Role number.
[00:33:36.950 - 00:33:37.950] Four digits.
[00:33:37.950 - 00:33:38.950] Four digits.
[00:33:38.950 - 00:33:40.950] Your role number.
[00:33:40.950 - 00:33:44.950] You replace this label with your role number.
[00:33:44.950 - 00:33:45.950] Four digits.
[00:33:45.950 - 00:33:46.950] That's it.
[00:33:46.950 - 00:33:48.950] No ways to write.
[00:33:48.950 - 00:33:50.950] No need to write your name.
[00:33:50.950 - 00:33:53.950] Title, you can change.
[00:33:53.950 - 00:33:54.950] Yes.
[00:33:54.950 - 00:33:57.950] Actually, for the last year's presentation.
[00:33:57.950 - 00:34:01.950] Title, you can change in any multiple ways.
[00:34:01.950 - 00:34:05.950] But your document, your response,
[00:34:05.950 - 00:34:09.950] your answers must be labeled with your role number
[00:34:09.950 - 00:34:11.950] and also write with your role number
[00:34:11.950 - 00:34:14.950] in the file, in the title file.
[00:34:15.950 - 00:34:16.950] Okay.
[00:34:16.950 - 00:34:20.190] Good.
[00:34:23.190 - 00:34:26.190] Again, don't mention your name or student's ID
[00:34:26.190 - 00:34:28.190] anywhere in your document.
[00:34:28.190 - 00:34:32.590] Also, whenever you get your document,
[00:34:32.590 - 00:34:35.590] whenever you unpack your document,
[00:34:35.590 - 00:34:38.590] what do you do with this RMD file?
[00:34:38.590 - 00:34:44.570] You save it on the hard drive.
[00:34:44.570 - 00:34:46.570] You make a local copy.
[00:34:46.570 - 00:34:47.570] You open.
[00:34:47.570 - 00:34:50.570] You unzip your archive.
[00:34:50.570 - 00:34:53.570] You unpack it and create a local copy.
[00:34:53.570 - 00:34:57.570] And then, again, you convert it to different fields.
[00:34:57.570 - 00:35:01.570] Again, there were situations when students
[00:35:01.570 - 00:35:07.740] were going to a studio crash or something.
[00:35:07.740 - 00:35:08.740] I don't know.
[00:35:08.740 - 00:35:12.740] I wasn't like checking out all of them all the time.
[00:35:12.740 - 00:35:14.740] All of that.
[00:35:14.740 - 00:35:15.740] So, yeah.
[00:35:15.740 - 00:35:40.810] It's not a notation.
[00:35:40.810 - 00:35:46.060] Maybe after this lecture, we will try it out.
[00:35:46.060 - 00:35:47.060] Okay.
[00:35:47.060 - 00:35:50.060] This is a very solid example.
[00:35:50.060 - 00:35:54.060] Take the 3D maneuvers of pretty much a 3D.
[00:35:54.060 - 00:35:56.060] It can be dirty in any possible way,
[00:35:56.060 - 00:35:59.060] but during these four challenges,
[00:35:59.060 - 00:36:02.060] like the problems that people in this world
[00:36:02.060 - 00:36:05.060] are going to encounter are very impossible.
[00:36:05.060 - 00:36:08.060] Duplications, some of your values.
[00:36:08.060 - 00:36:13.060] So, that's why please understand
[00:36:13.060 - 00:36:23.060] in possible ways how your data can be bad.
[00:36:23.060 - 00:36:25.060] What can be wrong with the data?
[00:36:25.060 - 00:36:27.060] There are just only...
[00:36:27.060 - 00:36:29.060] We don't try to solve all the problems
[00:36:29.060 - 00:36:32.060] of 3D, but it's not a solution.
[00:36:32.060 - 00:36:35.060] So, this is the problem for you.
[00:36:35.060 - 00:36:39.060] So, that's why there are pretty much standard maneuvers
[00:36:39.060 - 00:36:47.440] that you may need to...
[00:36:47.440 - 00:36:50.440] If you somehow get such passages checked
[00:36:50.440 - 00:36:51.440] with data carefully,
[00:36:51.440 - 00:36:56.440] that's very likely to be something that won't build the data.
[00:36:56.440 - 00:36:57.440] Okay?
[00:36:57.440 - 00:37:02.160] Standard pairs are shown here.
[00:37:02.160 - 00:37:05.160] That one means pretty much enough.
[00:37:05.160 - 00:37:06.160] Okay?
[00:37:06.160 - 00:37:12.970] We don't decide that you...
[00:37:12.970 - 00:37:14.970] Sometimes data can be really good,
[00:37:14.970 - 00:37:18.970] but we don't decide that you are going to solve
[00:37:18.970 - 00:37:21.970] all the problems that you are going to solve.
[00:37:21.970 - 00:37:25.970] So, this is the data that you are going to solve.
[00:37:25.970 - 00:37:32.100] In any case, there is no evidence today
[00:37:32.100 - 00:37:41.780] that naked data is suitable for your analysis.
[00:37:41.780 - 00:37:47.780] Generally, we expect you to use clean data by the data,
[00:37:47.780 - 00:37:50.780] but if you keep your analysis,
[00:37:50.780 - 00:37:57.340] if you still decide that data is more likely to be good,
[00:37:57.340 - 00:37:58.340] any other problems,
[00:37:58.340 - 00:38:01.340] these are the things you are able to solve...
[00:38:01.340 - 00:38:04.060] Okay?
[00:38:04.060 - 00:38:08.710] Contiguous data.
[00:38:08.710 - 00:38:10.710] How we describe this?
[00:38:10.710 - 00:38:12.710] We should work with it.
[00:38:12.710 - 00:38:16.710] If the independent variable is categorical,
[00:38:16.710 - 00:38:19.710] then we could use box plots or mister plots,
[00:38:19.710 - 00:38:21.710] stream charts.
[00:38:21.710 - 00:38:24.710] If the independent variable is categorical,
[00:38:24.710 - 00:38:26.710] but the data are fair,
[00:38:26.710 - 00:38:30.710] we would want to use something that highlights the fact
[00:38:30.710 - 00:38:31.710] that the data are fair,
[00:38:31.710 - 00:38:35.710] that we are measuring the difference between both measures,
[00:38:35.710 - 00:38:37.710] both conditions that we measure.
[00:38:37.710 - 00:38:41.710] So, this is the histogram of the differences,
[00:38:41.710 - 00:38:43.710] or we want the primary points,
[00:38:43.710 - 00:38:48.710] and we need them with the blue lines.
[00:38:48.710 - 00:38:51.710] So, we can show the direction of the data.
[00:38:51.710 - 00:39:00.500] If all of the data are continuous,
[00:39:00.500 - 00:39:04.500] then we should use scattered points
[00:39:04.500 - 00:39:10.820] for data art.
[00:39:10.820 - 00:39:12.820] If it's categorical,
[00:39:12.820 - 00:39:19.090] then we don't have any other variable.
[00:39:19.090 - 00:39:22.090] If we keep, we use only categorical data
[00:39:22.090 - 00:39:24.090] for some method of time,
[00:39:24.090 - 00:39:26.090] then we use five charts, four charts,
[00:39:26.090 - 00:39:28.090] and five charts, four charts, and five tables.
[00:39:28.090 - 00:39:33.330] Any questions about which one we use
[00:39:33.330 - 00:39:35.330] to describe the data?
[00:39:35.330 - 00:39:41.550] Any questions?
[00:39:41.550 - 00:39:44.090] Okay.
[00:39:44.090 - 00:39:46.090] Any questions about how to visualize
[00:39:46.090 - 00:39:49.090] different kinds of data?
[00:39:49.090 - 00:39:52.090] These are pretty much standard choices,
[00:39:52.090 - 00:39:58.980] so nothing too sophisticated.
[00:39:58.980 - 00:40:05.600] The levels you need to make beautiful,
[00:40:05.600 - 00:40:08.600] you need to change the title of the plots,
[00:40:08.600 - 00:40:11.600] it will be good, make them more readable.
[00:40:11.600 - 00:40:13.600] The more beautiful you make,
[00:40:13.600 - 00:40:15.600] the better score you are going to get.
[00:40:15.600 - 00:40:28.230] It should be, well, I definitely,
[00:40:28.230 - 00:40:32.670] if we go back here, we can see that here,
[00:40:33.670 - 00:40:35.670] the plots, the format is good.
[00:40:35.670 - 00:40:37.670] Well, this one is a good label.
[00:40:37.670 - 00:40:40.670] I would say I like this sort of labels.
[00:40:40.670 - 00:40:42.670] I don't like this sort of labels
[00:40:42.670 - 00:40:48.670] because, well, this excess label is not good, right?
[00:40:48.670 - 00:40:53.670] I like, here labels, I don't really like,
[00:40:53.670 - 00:40:57.670] but the plots themselves are supposed to be used
[00:40:57.670 - 00:41:00.670] at the A4 page.
[00:41:00.670 - 00:41:03.670] So this actually excess labels are slightly,
[00:41:03.670 - 00:41:07.240] slightly too small.
[00:41:07.240 - 00:41:13.880] Yeah, that's a disadvantage.
[00:41:13.880 - 00:41:18.120] Any other questions?
[00:41:18.120 - 00:41:19.120] How to deal with data?
[00:41:19.120 - 00:41:22.120] There are plenty of recommendations
[00:41:22.120 - 00:41:24.120] for which to use statistical tests
[00:41:24.120 - 00:41:27.120] to use in order to analyze different kinds of data.
[00:41:27.120 - 00:41:32.120] So, likewise, you can read it by yourself.
[00:41:32.120 - 00:41:35.120] Here I showed just one, just one,
[00:41:35.120 - 00:41:38.120] just a small chart that will allow you
[00:41:38.120 - 00:41:41.120] to choose the progress that is the process
[00:41:41.120 - 00:41:48.120] if you are asking to use the test.
[00:41:48.120 - 00:41:52.120] Here today, continuous, let me use.
[00:41:52.120 - 00:41:56.370] In the test, actually, this semester,
[00:41:56.370 - 00:42:01.370] we were more focused on continuous data
[00:42:01.370 - 00:42:04.370] based on the independent and categorical data
[00:42:04.370 - 00:42:07.370] and categorical grouping variables.
[00:42:07.370 - 00:42:10.370] In most cases, T-test or 1-T-test,
[00:42:10.370 - 00:42:12.370] they should be applied.
[00:42:12.370 - 00:42:16.370] Or maybe, in some cases, you may need to use some basis
[00:42:16.370 - 00:42:21.670] to learn a few things that you can use
[00:42:21.670 - 00:42:23.670] to analyze your data.
[00:42:23.670 - 00:42:25.670] What is the reason for this?
[00:42:25.670 - 00:42:27.670] A simulation, continuous simulation.
[00:42:27.670 - 00:42:34.500] A single record is a single view
[00:42:34.500 - 00:42:35.500] to write them explicitly.
[00:42:35.500 - 00:42:37.500] If you write a statistical test,
[00:42:37.500 - 00:42:40.500] then very likely you will value
[00:42:40.500 - 00:42:43.500] from writing your statistical record
[00:42:43.500 - 00:42:44.500] which is very exclusive.
[00:42:44.500 - 00:42:47.500] Why is it so important for us?
[00:42:47.500 - 00:42:49.500] Well, let me say that you are going to use it
[00:42:49.500 - 00:42:52.500] too often during your work, your actual analysis,
[00:42:52.500 - 00:42:54.500] but it is good to demonstrate
[00:42:54.500 - 00:42:58.500] that you understand what your action is doing, right?
[00:42:58.500 - 00:43:02.500] And in some cases, some tasks, they may ask you
[00:43:02.500 - 00:43:05.500] to use exactly one-sided test.
[00:43:05.500 - 00:43:07.500] If you use a two-sided test,
[00:43:07.500 - 00:43:09.500] will you get the highest score?
[00:43:09.500 - 00:43:24.130] If you are asked to run a one-sided test,
[00:43:24.130 - 00:43:28.130] then if you do a two-sided test,
[00:43:28.130 - 00:43:30.130] what do you think your score is going to be?
[00:43:30.130 - 00:43:35.070] Don't say that it will be low,
[00:43:35.070 - 00:43:37.070] but it will definitely be low,
[00:43:37.070 - 00:43:44.070] because we are mixed with one-sided test.
[00:43:44.070 - 00:43:49.180] In this case, you must use a one-sided test.
[00:43:49.180 - 00:43:52.180] And that's why we want you to behave,
[00:43:52.180 - 00:43:56.180] and in this case, you will need to explicitly formulate
[00:43:56.180 - 00:44:00.180] the correct statistical performance.
[00:44:00.180 - 00:44:03.180] It is not difficult, so that's why this,
[00:44:03.180 - 00:44:06.180] but still practice formulating statistical performance.
[00:44:06.180 - 00:44:18.720] If there is no particular requirement,
[00:44:18.720 - 00:44:23.720] then very likely the two-sided test is an appropriate choice.
[00:44:23.720 - 00:44:33.100] Discuss your results.
[00:44:33.100 - 00:44:38.100] Please don't write things.
[00:44:38.100 - 00:44:44.550] Don't present only a p-value.
[00:44:44.550 - 00:44:47.550] Not only a p-value, but also,
[00:44:47.550 - 00:44:50.550] keep in mind the estimates,
[00:44:50.550 - 00:44:53.550] some of these things,
[00:44:53.550 - 00:44:56.550] and the order of the units.
[00:44:56.550 - 00:45:02.950] So in many cases, you may be like,
[00:45:02.950 - 00:45:06.950] in many cases, there is much more,
[00:45:06.950 - 00:45:09.950] it is much better that you just write here,
[00:45:09.950 - 00:45:11.950] that you can put a difference,
[00:45:11.950 - 00:45:17.340] that you write, not completely,
[00:45:17.340 - 00:45:20.340] but how much the difference, in some ways,
[00:45:20.340 - 00:45:22.340] that if we're talking about p-values,
[00:45:22.340 - 00:45:25.340] you can present the magnitude of difference,
[00:45:25.340 - 00:45:31.340] or maybe a focused p-value, present the p-value.
[00:45:31.340 - 00:45:35.340] Also, it will be very good to explain what this is.
[00:45:35.340 - 00:45:43.900] Then for the discussion of results,
[00:45:43.900 - 00:45:49.900] you need to recall that you are not only data analysts,
[00:45:49.900 - 00:45:56.900] you are also biologists.
[00:45:56.900 - 00:45:59.900] Are you?
[00:45:59.900 - 00:46:01.900] Are you a biologist?
[00:46:01.900 - 00:46:02.900] How about you?
[00:46:02.900 - 00:46:04.900] Are you a biologist?
[00:46:04.900 - 00:46:09.600] Are you a biologist in the future?
[00:46:09.600 - 00:46:11.600] But you are in the biomedical side,
[00:46:11.600 - 00:46:13.600] biomedical informatics, right?
[00:46:13.600 - 00:46:16.600] So that's why you're also a biologist.
[00:46:16.600 - 00:46:22.600] You need to write something about what your data,
[00:46:22.600 - 00:46:30.650] what your results mean from the biological point of view,
[00:46:30.650 - 00:46:35.940] one important thing.
[00:46:35.940 - 00:46:44.900] If you think that the power of the study is not good enough,
[00:46:44.900 - 00:46:47.900] then it is possible to say that,
[00:46:47.900 - 00:46:51.900] yeah, our study requires a higher sample size.
[00:46:51.900 - 00:46:52.900] But there is a problem.
[00:46:52.900 - 00:46:53.900] There is a problem.
[00:46:53.900 - 00:46:54.900] Okay, there is a problem.
[00:46:54.900 - 00:46:59.900] If you do this, you need to explain why the thing is so good.
[00:46:59.900 - 00:47:01.900] If you explain why the thing is so good.
[00:47:01.900 - 00:47:06.900] And for full power analysis, you need to explicitly write
[00:47:06.900 - 00:47:11.900] the power, what the power of your study is,
[00:47:11.900 - 00:47:16.900] and how many, where it is, you need to do that.
[00:47:16.900 - 00:47:21.900] So if you write something about the sample size,
[00:47:21.900 - 00:47:26.900] you will need to give a more profound explanation.
[00:47:26.900 - 00:47:37.720] Again, give the task, give the task size,
[00:47:37.720 - 00:47:40.720] calculate the desired sample size,
[00:47:40.720 - 00:47:44.720] then you never need to do that power analysis.
[00:47:44.720 - 00:47:46.720] Absolutely yes.
[00:47:46.720 - 00:47:48.720] Give the study value,
[00:47:48.720 - 00:47:53.720] then give the task a thousand values to the power analysis.
[00:47:53.720 - 00:47:58.720] Maybe, maybe, up to you.
[00:47:58.720 - 00:48:25.900] You will wait and say again, up to you.
[00:48:25.900 - 00:48:31.900] But one thing that I want to stress,
[00:48:31.900 - 00:48:33.900] don't write memoirs.
[00:48:33.900 - 00:48:35.900] Okay, don't write memoirs.
[00:48:35.900 - 00:48:37.900] I don't want to read, you know,
[00:48:37.900 - 00:48:42.900] I don't want to read the Travel to the West novel.
[00:48:42.900 - 00:48:45.900] It is a coding challenge, it is an assignment,
[00:48:45.900 - 00:48:47.900] just a simple assignment.
[00:48:47.900 - 00:48:52.900] I don't want to read the whole books of Travel to the West.
[00:48:52.900 - 00:49:02.480] Okay, be precise, be short enough.
[00:49:02.480 - 00:49:04.480] No one wants to read.
[00:49:04.480 - 00:49:07.480] I know that if you throw your task to AI,
[00:49:07.480 - 00:49:10.480] it will give you that huge right.
[00:49:10.480 - 00:49:13.480] I don't want to read all of them.
[00:49:13.480 - 00:49:16.480] Please, be reasonably short.
[00:49:16.480 - 00:49:19.480] And in this case, power analysis can be useful.
[00:49:19.480 - 00:49:22.480] But if you just have clear data,
[00:49:22.480 - 00:49:24.480] I can do this, I can do that.
[00:49:24.480 - 00:49:25.480] No.
[00:49:25.480 - 00:49:28.480] We want your story, we want your discussion,
[00:49:28.480 - 00:49:30.480] because it is easy.
[00:49:30.480 - 00:49:34.580] See?
[00:49:34.580 - 00:49:35.580] Any questions?
[00:49:35.580 - 00:49:47.540] Don't prepare for this challenge.
[00:49:47.540 - 00:49:50.540] While it's up for you, set up your AI accounts
[00:49:50.540 - 00:49:51.540] and everything else.
[00:49:51.540 - 00:49:55.540] Never do not forget writing cheat sheets,
[00:49:55.540 - 00:50:05.540] review materials, and write down some useful
[00:50:05.540 - 00:50:06.540] coding manuals.
[00:50:06.540 - 00:50:16.850] This part is reasonably simple, reasonably simple.
[00:50:16.850 - 00:50:20.850] One more thing that we need to learn important,
[00:50:20.850 - 00:50:28.800] an example is to learn how to meet armor downpile.
[00:50:28.800 - 00:50:32.800] You will not meet by your strength.
[00:50:32.800 - 00:50:33.800] That's also good.
[00:50:33.800 - 00:50:36.800] But in the context of this coding challenge,
[00:50:36.800 - 00:50:39.800] you need to know how to meet armor downpile
[00:50:39.800 - 00:50:43.800] and create and be a pilot of you.
[00:50:43.800 - 00:50:50.110] So you need to understand how armor down
[00:50:50.110 - 00:50:54.110] can be converted to something.
[00:50:54.110 - 00:50:57.110] So please practice it.
[00:50:57.110 - 00:51:06.580] Be aware about the possible limitations of armor downpile
[00:51:06.580 - 00:51:08.580] and more important to the latex.
[00:51:08.580 - 00:51:13.380] Be aware about possible limitations.
[00:51:13.380 - 00:51:17.380] You are not going to encounter problems with...
[00:51:17.380 - 00:51:20.380] I don't think...
[00:51:20.380 - 00:51:23.380] If I recall correctly, the computers are set
[00:51:23.380 - 00:51:28.380] like art on the computers, it is set to English language.
[00:51:28.380 - 00:51:31.380] So you are not supposed to encounter Chinese characters
[00:51:31.380 - 00:51:32.380] anytime.
[00:51:32.380 - 00:51:35.380] But remember that latex, normally,
[00:51:35.380 - 00:51:40.380] it doesn't really like other lenses.
[00:51:40.380 - 00:51:44.380] It doesn't really like anything except for late
[00:51:44.380 - 00:51:45.380] or nasty characters.
[00:51:45.380 - 00:51:48.380] That's a more precise explanation.
[00:51:48.380 - 00:51:52.380] It doesn't like asking anything except for nasty characters.
[00:51:53.380 - 00:51:56.380] If you encounter more nasty characters somewhere,
[00:51:56.380 - 00:51:58.380] then you will be assessed.
[00:51:58.380 - 00:52:04.380] Give me gem latex and give me gem latex.
[00:52:04.380 - 00:52:06.380] And you will need to see that.
[00:52:06.380 - 00:52:10.380] You need to find a way to overcome this problem like we need.
[00:52:10.380 - 00:52:12.380] You can not ask the character
[00:52:12.380 - 00:52:15.380] or you will need to change the outfit
[00:52:15.380 - 00:52:18.380] for who you get the picture to.
[00:52:19.380 - 00:52:22.380] That people subsequently convert to India.
[00:52:22.380 - 00:52:25.380] However, I must say that, obviously,
[00:52:25.380 - 00:52:28.380] I really like latex generating in India.
[00:52:28.380 - 00:52:31.380] So Microsoft is more...
[00:52:31.380 - 00:52:37.380] I don't mark it lower, but I don't really like it.
[00:52:37.380 - 00:52:39.380] I like it much less.
[00:52:39.380 - 00:52:47.660] I think it's going to be some unconscious bias.
[00:52:47.660 - 00:52:55.870] I think you can...
[00:52:55.870 - 00:53:00.870] In general, speaking, you're not supposed to get one production
[00:53:00.870 - 00:53:02.870] because you need to be in Microsoft.
[00:53:02.870 - 00:53:07.870] So you need to be from the top east side,
[00:53:07.870 - 00:53:08.870] right?
[00:53:08.870 - 00:53:09.870] Right?
[00:53:09.870 - 00:53:16.760] I can do it.
[00:53:16.760 - 00:53:17.760] Way number one.
[00:53:17.760 - 00:53:20.760] I mark down PDA compilators.
[00:53:20.760 - 00:53:21.760] Way number two.
[00:53:21.760 - 00:53:24.760] I mark down to Microsoft Office.
[00:53:24.760 - 00:53:28.540] And that's me.
[00:53:28.540 - 00:53:29.540] Okay?
[00:53:29.540 - 00:53:30.540] Alma?
[00:53:30.540 - 00:53:34.500] Yeah, Microsoft Office.
[00:53:34.500 - 00:53:38.980] But again,
[00:53:39.980 - 00:53:40.980] latex...
[00:53:40.980 - 00:53:42.980] My preference is latex generated PDF
[00:53:42.980 - 00:53:45.980] is only my personal opinion.
[00:53:45.980 - 00:53:50.980] So you will mark equally well for generating
[00:53:50.980 - 00:53:54.980] any sort of PDF like for using the Microsoft Office
[00:53:54.980 - 00:54:00.710] or latex generated PDF in the main argument.
[00:54:00.710 - 00:54:02.710] So we just want to be sure
[00:54:02.710 - 00:54:05.710] that you are able to generate armor,
[00:54:05.710 - 00:54:07.710] to use armor down the program.
[00:54:07.710 - 00:54:09.710] This is what we want to see.
[00:54:09.710 - 00:54:13.710] If you are able to convert armor down to anything.
[00:54:13.710 - 00:54:14.710] Good.
[00:54:14.710 - 00:54:15.710] So go.
[00:54:15.710 - 00:54:20.980] They jump down.
[00:54:20.980 - 00:54:22.980] So for you, you need to...
[00:54:22.980 - 00:54:24.980] Meanwhile, you need to learn how it works.
[00:54:24.980 - 00:54:26.980] So here is a tool.
[00:54:26.980 - 00:54:31.980] Here is a tool in charge of how armor down this...
[00:54:31.980 - 00:54:33.980] How armor down...
[00:54:33.980 - 00:54:36.980] See, we have found ourselves converted to mark down
[00:54:36.980 - 00:54:38.980] through mark, so you execute the goal.
[00:54:38.980 - 00:54:41.980] Then you convert this mark down file
[00:54:41.980 - 00:54:43.980] just to something else.
[00:54:43.980 - 00:54:47.980] You need some other tool that you do under...
[00:54:50.980 - 00:54:53.980] And then you can use it here.
[00:54:53.980 - 00:54:56.980] So possible problems can be here.
[00:54:56.980 - 00:54:58.980] I need to use latex generated PDF
[00:54:58.980 - 00:55:02.980] like Roman rule here and here.
[00:55:02.980 - 00:55:08.120] We just like the problem with the code that you wrote
[00:55:08.120 - 00:55:11.120] or with the latex itself.
[00:55:11.120 - 00:55:15.120] So you need to be able to write something that is useful.
[00:55:15.120 - 00:55:16.120] Latex.
[00:55:16.120 - 00:55:18.120] So latex is...
[00:55:18.120 - 00:55:21.120] You need to know how it works.
[00:55:21.120 - 00:55:25.120] So the safest option is you don't use long-asking arrows.
[00:55:25.120 - 00:55:26.120] Okay?
[00:55:26.120 - 00:55:27.120] Okay.
[00:55:27.120 - 00:55:31.120] If you use Microsoft Office more,
[00:55:31.120 - 00:55:38.120] then usually you just need to be able to write function of code.
[00:55:38.120 - 00:55:43.120] But just remember that next year there will be a course about latex.
[00:55:43.120 - 00:55:46.980] Okay.
[00:55:46.980 - 00:55:47.980] Dividing...
[00:55:47.980 - 00:55:49.980] You need to know how to divide.
[00:55:49.980 - 00:55:55.980] Normally, you can accept or throw in the error response to AI.
[00:55:55.980 - 00:55:59.980] You can post or try something else yourself.
[00:55:59.980 - 00:56:03.980] For example, you can check whether the mark down file was generated,
[00:56:03.980 - 00:56:06.980] so whether your code was executed.
[00:56:06.980 - 00:56:12.980] And maybe there are some problems with the text file.
[00:56:12.980 - 00:56:14.980] So latex was the problem.
[00:56:14.980 - 00:56:17.980] Let's see how it works.
[00:56:17.980 - 00:56:20.980] I didn't get this slide.
[00:56:20.980 - 00:56:22.980] It's going to be fine.
[00:56:22.980 - 00:56:26.980] So check the intermediate steps.
[00:56:26.980 - 00:56:36.510] Check the error messages you get.
[00:56:37.510 - 00:56:44.510] In any case, if you fail to divide your code,
[00:56:44.510 - 00:56:47.510] and you don't see any hopeless problems,
[00:56:47.510 - 00:56:53.510] you can let me know about the problem, that there is a certain problem.
[00:56:53.510 - 00:57:02.510] I must not mention that very unlikely that I will accept possible issues.
[00:57:02.510 - 00:57:07.510] In my experience, in most cases, problems were not with the software or hardware,
[00:57:07.510 - 00:57:11.510] but problems were with the user.
[00:57:11.510 - 00:57:16.510] However, last year I still recall there were situations
[00:57:16.510 - 00:57:23.510] where I needed to be involved and try to solve the problem.
[00:57:23.510 - 00:57:28.510] So if you encounter problems and you think you can't solve, you can call me.
[00:57:28.510 - 00:57:32.510] Maybe I will be able to help you.
[00:57:32.510 - 00:57:34.510] In some situations, I will actually eat them.
[00:57:34.510 - 00:57:41.510] It will help you directly if I see that the problem is actually based on the convenience.
[00:57:41.510 - 00:57:47.510] Or I will just take a record so you will be able to apply for acceptable circumstances.
[00:57:47.510 - 00:57:52.510] In the worst case, submit whatever you have.
[00:57:52.510 - 00:57:58.510] If you have an armored down file or an art script, it is fine.
[00:57:58.510 - 00:58:02.510] You will get penalized that this penalty is not severe.
[00:58:02.510 - 00:58:09.180] Maybe five or something points, up to five points or something.
[00:58:09.180 - 00:58:15.180] Out of one hand, it's really like, what you need to do, your code must be really usable.
[00:58:15.180 - 00:58:19.180] That's the only thing that's natural.
[00:58:19.180 - 00:58:25.180] If you write good code but fail to read it,
[00:58:25.180 - 00:58:33.180] it is more acceptable than you write bad code.
[00:58:33.180 - 00:58:46.030] Firstly, I will write the exact location where it needs to go.
[00:58:46.030 - 00:58:57.670] I will write the exact location where it needs to go,
[00:58:57.670 - 00:59:03.670] but it will be in the building between the anniversary of the year.
[00:59:03.670 - 00:59:07.670] From 10 to 12, on Thursday.
[00:59:07.670 - 00:59:11.180] I think it's happy.
[00:59:11.180 - 00:59:13.180] Thank you for your attention people.


---

# FILE: 05_File_Index.md

# 原始课程文件索引（供 GPT/人工按需上传）

说明：以下为 `D:/学习资料/2-ADS` 下原始文件的索引；本包未复制的 Practical/Tutorial/大多数 PDF，请从原目录上传。


## Lecture/

| 文件 | 大小 | 说明 |
|---|---:|---|
| `Lecture/ADS2_Lec_1.10_Comparing_two_means_using_simulation.pdf` | 1.5 MB | W10 Lecture slides |
| `Lecture/ADS2_Lec_1.11_The_t-test_how_it_works.pdf` | 974 KB | W11 Lecture slides |
| `Lecture/ADS2_Lec_1.12_The_t-test_applications_and_variants_pre.pdf` | 558 KB | W12 Lecture slides |
| `Lecture/ADS2_Lec_1.13_Planning_a_data_analysis_pipeline.html` | 6.1 MB | W13 Lecture slides (HTML) |
| `Lecture/ADS2_Lec_1.14_Power_analysis_in_R.pdf` | 1.6 MB | W14 Lecture slides |
| `Lecture/ADS2_Lec_1.1_Introduction_and_Recalling_R.pdf` | 944 KB | W1 Lecture slides |
| `Lecture/ADS2_Lec_1.2_Intuition_and_Probability.pdf` | 1.4 MB | W2 Lecture slides |
| `Lecture/ADS2_Lec_1.3_Sampling_and_Data_Collection.pdf` | 1.0 MB | W3 Lecture slides |
| `Lecture/ADS2_Lec_1.5_Sampling_distributions_and_the_Central_Limit_Theorem.pdf` | 5.1 MB | W5 Lecture slides |
| `Lecture/ADS2_Lec_1.6_Hypothesis_testing.pptx` | 25.8 MB | W6 Lecture slides (PPTX) |
| `Lecture/ADS2_Lec_1.7_Getting_and_cleaning_data.pdf` | 1.1 MB | W7 Lecture slides |
| `Lecture/ADS2_Lec_1.7_Working_with_text-based_data.pdf` | 323 KB | W7 Lecture slides |
| `Lecture/ADS2_Lec_1.8_Data_Visualisation_in_R.pdf` | 3.4 MB | W8 Lecture slides |
| `Lecture/ADS2_Lec_1.9_R_Markdown_WanluLiu.pdf` | 7.7 MB | W9 Lecture slides |
| `Lecture/Lec_1.15.html` | 735 KB | W15 Lecture slides (HTML): open-book coding challenge |
| `Lecture/朋辈辅学_ADS2_李牧轩_261218.pdf` | 2.6 MB | Peer tutoring notes (Chinese) — optional |

## Practical/

| 文件 | 大小 | 说明 |
|---|---:|---|
| `Practical/2026-27-ads2-s1w13P-notes.pdf` | 226 KB | W13 Practical / notes |
| `Practical/2026-27-ads2-s1w13P.pdf` | 134 KB | W13 Practical / notes |
| `Practical/ADS2_Prac_1.10_Practical.pdf` | 187 KB | W10 Practical / data / solution |
| `Practical/ADS2_Prac_1.10_Practical_solutions.pdf` | 248 KB | W10 Practical / data / solution |
| `Practical/ADS2_Prac_1.11_OrionTemp.csv` | 587 KB | W11 Practical / data / solution |
| `Practical/ADS2_Prac_1.11_Practical.pdf` | 232 KB | W11 Practical / data / solution |
| `Practical/ADS2_Prac_1.12_Practical.pdf` | 157 KB | W12 Practical / data / solution |
| `Practical/ADS2_Prac_1.12_blood_pressure.txt` | 3 KB | W12 Practical / data / solution |
| `Practical/ADS2_Prac_1.12_example_code.pdf` | 220 KB | W12 Practical / data / solution |
| `Practical/ADS2_Prac_1.1_Practical.pdf` | 303 KB | W1 Practical / data / solution |
| `Practical/ADS2_Prac_1.1_Practical_notes.pdf` | 276 KB | W1 Practical / data / solution |
| `Practical/ADS2_Prac_1.2_Chicago2013.csv` | 2 KB | W2 Practical / data / solution |
| `Practical/ADS2_Prac_1.2_Practical-1.2.pdf` | 149 KB | W2 Practical / data / solution |
| `Practical/ADS2_Prac_1.5_Practical-1.5.pdf` | 196 KB | W5 Practical / data / solution |
| `Practical/ADS2_Prac_1.5_dragons.csv` | 2 KB | W5 Practical / data / solution |
| `Practical/ADS2_Prac_1.7_Practical.pdf` | 197 KB | W7 Practical / data / solution |
| `Practical/ADS2_Prac_1.7_Practical_solution.pdf` | 2.1 MB | W7 Practical / data / solution |
| `Practical/ADS2_Prac_1.7_Rdata_diamonds_samples100_mdf.csv` | 5 KB | W7 Practical / data / solution |
| `Practical/ADS2_Prac_1.7_Tests_PGP3.txt` | 51 KB | W7 Practical / data / solution |
| `Practical/ADS2_Prac_1.7_wnv.csv` | 3.4 MB | W7 Practical / data / solution |
| `Practical/ADS2_Prac_1.8_Practical.pdf` | 1.8 MB | W8 Practical / data / solution |
| `Practical/ADS2_Prac_1.9_Bridge.png` | 4.7 MB | W9 Practical / data / solution |
| `Practical/ADS2_Prac_1.9_Practical.pdf` | 5.0 MB | W9 Practical / data / solution |
| `Practical/ADS2_Prac_1.9_mice.csv` | 2 KB | W9 Practical / data / solution |
| `Practical/Practical13_answers.Rmd` | 33 KB | Practical 13 (our synthetic-data exercise, not official) |
| `Practical/synthetic_clean_for_checking.csv` | 2 KB | Practical 13 (our synthetic-data exercise, not official) |
| `Practical/synthetic_key.csv` | 2 KB | Practical 13 (our synthetic-data exercise, not official) |

## Tutorial/

| 文件 | 大小 | 说明 |
|---|---:|---|
| `Tutorial/ADS2_Tut_1.10_Problem-Set-Solution.pdf` | 173 KB | W10 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.10_Problem-Set.pdf` | 118 KB | W10 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.11_Problem-Set-Solutions.pdf` | 244 KB | W11 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.11_Problem-Set.pdf` | 155 KB | W11 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.11_barley.txt` | 0 KB | W11 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.12_Problem-Set-Notes.pdf` | 254 KB | W12 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.12_Problem-Set.pdf` | 120 KB | W12 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.12_mice_weights.txt` | 0 KB | W12 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.13_Problem-Set.pdf` | 84 KB | W13 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.1_Introduction_and_Recalling_R.pdf` | 183 KB | W1 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.1_Problem_Set_1.1,_Notes.pdf` | 187 KB | W1 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.2_Extra_R_Refresher_-_Conditions,_Loops,_and_Apply.pdf` | 280 KB | W2 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.2_Problem_Set_1.2.pdf` | 169 KB | W2 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.2_Problem_Set_1.2_Notes.pdf` | 244 KB | W2 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.4_Problem-Set-1.4-Notes.pdf` | 415 KB | W4 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.4_Problem-Set-1.4.pdf` | 221 KB | W4 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.4_Surveillance_report_of_Zika_virus_among_Canadian_travellers_returning_from_the_Americas.pdf` | 89 KB | W4 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.4_Tutorial-1.4.pdf` | 168 KB | W4 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.5_Problem-Set-1.5.pdf` | 153 KB | W5 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.5_Problem_Set_1.5_Notes.pdf` | 226 KB | W5 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.6_Bohannon_2015.pdf` | 3.4 MB | W6 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.6_Paton_2000.pdf` | 403 KB | W6 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.6_Problem_Set_1.6.pdf` | 147 KB | W6 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.6_Problem_Set_1.6_Notes.pdf` | 155 KB | W6 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.6_Tutorial-1.6.pdf` | 171 KB | W6 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.7_Problem-Set-Notes.pdf` | 266 KB | W7 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.7_Problem-Set.pdf` | 248 KB | W7 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.8_GDP.csv` | 134 KB | W8 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.8_Problem-Set.pdf` | 317 KB | W8 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.9_Problem-Set-Notes.pdf` | 139 KB | W9 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.9_Problem-Set.pdf` | 242 KB | W9 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.9_R_Markdown_Getting-started.pdf` | 178 KB | W9 Tutorial / Problem Set / data / notes |
| `Tutorial/ADS2_Tut_1.9_mouse_report.Rmd` | 3 KB | W9 Tutorial / Problem Set / data / notes |

## 根目录

| 文件 | 大小 | 说明 |
|---|---:|---|
| `.RData` | 584 KB |  |
| `.Rhistory` | 19 KB |  |
| `1.1.R` | 2 KB |  |
| `1.2.R` | 1 KB |  |
| `1.5.R` | 0 KB |  |
| `ABMS2 2025-26 DA4 hypothesis.pptx` | 25.8 MB |  |
| `ADS2 course handbook 2026-27.pdf` | 316 KB | Course handbook |
| `ADS2_OpenBook_Coding_Challenge_最后一课录音整理.docx` | 42 KB | Last-class recording notes (docx) |
| `ADS2_Schedule_2026-27 semester 1.xlsx` | 26 KB | Semester 1 timetable |
| `ADS2_W1-W14_Lecture_考试速查总结.docx` | 55 KB | W1-W14 earlier notes (docx) |
| `ADS2_W1-W15_Lecture_精简复习笔记.docx` | 68 KB | W1-W15 15-page minimal notes (docx) |
| `ADS2_下载记录_2026-12-16.md` | 5 KB | Download record |


---

# FILE: W01_Introduction_and_R.md

# Week 1 — Introduction and Recalling R


---

来源提取文件：`ADS2_Lec_1.1_Introduction_and_Recalling_R.txt`

ADS2 Lecture 1.1
   Introduction

                     Dr Duncan MacGregor
                duncan.macgregor@ed.ac.uk

                       Semester 1, Week 1
                              2026-27
Well done for making it into year 2 of BMI
                You're a scientist!

                    What now?!
We're going to turn you into a Data Scientist

        Applied Data Science 2

       Objectives for this week
        Learn about how this course is organised
        Think about what data science is, and how to do it
        Refresh your knowledge of R
What is data science?

              Discuss: What is the difference between data and information?
What is data science?

              Discuss: What is the difference between data and information?
                     data is raw facts and measurements
                     two types: quantitative data and qualitative data
                     information is produced by giving structure to the data
What is data science?

              Discuss: What is the difference between data and information?
                     data is raw facts and measurements
                     two types: quantitative data and qualitative data
                     information is produced by giving structure to the data

        organising data, making sense, finding patterns, applying
        context
        joining dots: a simple, literal example is plotting a graph
        this is what the brain does!
What is data science?

              Discuss: What is the difference between data and information?
                     data is raw facts and measurements
                     two types: quantitative data and qualitative data
                     information is produced by giving structure to the data

        organising data, making sense, finding patterns, applying context
        joining dots: a simple, literal example is plotting a graph
        this is what the brain does!

           data science is a set of processes for turning data into information
What will you be doing in ADS2?

 In practise, data science is about statistics
 You learned some statistics and
 programming in 1st year
 Here you'll combine and apply these skills
 Understand probability and statistics
 through running computer simulations
Learning Objectives for ADS2

    After taking this course, you will be able to:

     Critically evaluate statistical representations in the scientific literature, as well as
        popular media

     Describe common methods for statistical inference and hypothesis testing,
        understand what data sets they can be applied to, and perform and interpret
        common hypothesis tests

     Understand the components of a dataset, handle and prepare raw data for further
        analysis, and display and describe datasets in meaningful ways, while considering
        ethical implications of data gathering, storage, analysis, and presentation

     Understand the probabilistic underpinnings of frequentist and Bayesian statistics
Learning Objectives for ADS2

    After taking this course, you will be able to:
     Critically evaluate statistical representations in the scientific literature, as well as

        popular media
     Describe common methods for statistical inference and hypothesis testing,

        understand what data sets they can be applied to, and perform and interpret
        common hypothesis tests
     Understand the components of a dataset, handle and prepare raw data for further
        analysis, and display and describe datasets in meaningful ways, while considering
        ethical implications of data gathering, storage, analysis, and presentation
     Understand the probabilistic underpinnings of frequentist and Bayesian statistics

      Discuss: Which of these do you have some experience with?
Course format                      Computers

     Weekly format                   You should bring your own
                                     computer. If you don't have
        1 Lecture                   one (or if it breaks down),
        1 Practical or Tutorial     contact course organisers as
        Weekly problem set          soon as possible.

          (optional)

     Take note
        Some weeks are different

          (due to holidays)
        Rooms vary with content,

          please double-check!
Assessment

      Summative (graded):

         Open-book timed coding challenge, semester 1 (30%)
              Semester 1 exam period

         Data analysis group project (30 %)
              Deadline: 16 April 2027, noon

         Open-book timed coding challenge, semester 2 (40 %)
              Semester 2 exam period

      Formative (for practise):

         Weekly problem set: mixture of maths, coding and discussion
           questions; should take around 1 hour to complete. Not graded,
           but notes will be provided at the end of the week

         Practice open-book coding challenge, semester 1
Credits for ADS2 and your UoE/ZJE degrees

          You require 55 ZJU credits* to progress to Y3.
          You require 240 UoE credits* to progress to Y3.

          * credits accumulated in Y1 and Y2

          This course is worth
                5 ZJU credits
                20 UoE credits

          This course contributes 3.3% to the final ZJU
          GPA (3.6% for international students).

          Your final UoE mark and classification is calculated from course marks in
          years 3 and 4. Marks for this course will still be included in your UoE
          degree transcript.
Course staff

      Course management

Dr Duncan MacGregor      Dr Dmytro Shytikov        Cheryl (Yanhui) Chen
  Course Organiser            Deputy CO               Course Admin
           UoE                    ZJUE                       ZJUE

Teaching staff

 Teaching staff from ZJE, ZJU and UoE
 Check weekly schedule and materials for details
Communication

      Discuss
Communication

      Discuss

          Where do you get information about the course?
          Who can help you with problems?
          Who should you complain to?
Communication

      Discuss

          Where do you get information about the course?
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates

          Who should you complain to?
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates

          Who should you complain to?
               Hopefully, there won't be reason to complain!
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates

          Who should you complain to?
               Hopefully, there won't be reason to complain!
               But if there is: course organiser, class reps
Feedback from previous years
Feedback from previous years

            We need a refresher on R from 1st year
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
                  Sometimes need to reinforce previous learning in the
                 applied context
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
                  Sometimes need to reinforce previous learning in the
                 applied context

            You are not posting complete solutions to problem sets
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
                  Sometimes need to reinforce previous learning in the
                 applied context

            You are not posting complete solutions to problem sets
                  Yes. Because...
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than
                                                                          the end result
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than the
                                                                          end result

                                                                        Because it's about
                                                                          learning to problem-
                                                                          solve, not about
                                                                          memorising the "correct"
                                                                           solution
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than the
                                                                          end result

                                                                        Because it's about
                                                                          learning to problem-
                                                                          solve, not about
                                                                          memorising the "correct"
                                                                           solution

                                                                        Because there will be no
                                                                          correct answer sheets in
                                                                          your job
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than the
                                                                          end result

                                                                        Because it's about
                                                                          learning to problem-
                                                                          solve, not about
                                                                          memorising the "correct"
                                                                           solution

                                                                        Because there will be no
                                                                          correct answer sheets in
                                                                          your job

                                                                        Because your solution
                                                                          may be better than
                                                                          mine!
Use of AI in class

            We do not forbid you from using AI in the class
            BUT, please try to learn to code and solve problems without it

            Good AI use works with human judgement
            You have to develop that judgement by doing things on your own

            The tasks on the course might be simple enough for AI to do alone,
            but you need to do these yourself to develop the skills for more complex tasks

            Some struggle is good!
            Too much AI use will affect your ability to think and learn
Use of AI in assessment

            In ADS2, we allow you to use AI in assessments
            It is very useful with complex and obscure code syntax
            We don't just assess the correct answer
            We assess you justifying and explaining your approach
            The relationship between data and questions is complex
            AI can get this wrong, and has done in previous exams
            We haven't found a fair way to restrict the use of AI in open book exams
Refresher on R

              Why do we use R?
               quick to code
               popular - so lots of tools built for it
               good visualisation tools
               good stats tools
Refresher on R

              Data types in R
               basic types  numeric, character, and logical (TRUE or FALSE)
               vectors  sequence or set of data of single type
               matrix  two-dimensional vector
               data frame  table that can contain data of multiple types
Refresher on R
Refresher on R

              Data Frames
               data frames contain several vectors, which can be different types
               each vector can have a label
Refresher on R

              Data Frames
               data frames contain several vectors, which can be different types
               each vector can have a label
Refresher on R

              Data Frames
               data frames contain several vectors, which can be different types
               each vector can have a label

               data frames are useful for packaging your data
               used for data import and for data plotting
Refresher on R

              Data Import
               In ADS2 mostly use data stored in .csv files
               import using read.csv()
Any questions?

                                 Talk to each other
                                 Use the discussion board!
                                 Email me duncan.macgregor@ed.ac.uk

               Objectives for this week
                Learn about how this course is organised
                Think about what data science is, and how to do it
                Refresh your knowledge of R



---

# FILE: W02_Intuition_and_Probability.md

# Week 2 — Intuition and Probability


---

来源提取文件：`ADS2_Lec_1.2_Intuition_and_Probability.txt`

    ADS2 Lecture 1.2
Intuition and Probability

                               Dr Duncan MacGregor
                          duncan.macgregor@ed.ac.uk

                                 Semester 1, Week 2
                                        2026-27
Intuition and Probability

             Objectives for this week
              Start thinking about numbers and probabilities
              Look at probability distributions and how to plot

                 these using histograms
              Use random number generation to simulate data
Intuition and Probability

             Objectives for this week
              Start thinking about numbers and probabilities
              Look at probability distributions and how to plot

                 these using histograms
              Use random number generation to simulate data
The world in numbers

        There are many types of data, but most of what we work with is numbers
        How do we translate the world into numbers?
The world in numbers

        There are many types of data, but most of what we work with is numbers
        How do we translate the world into numbers?

              - mostly by measuring and counting
              - but often too many to count, or things are difficult to measure
The world in numbers

        There are many types of data, but most of what we work with is numbers
        How do we translate the world into numbers?

              - mostly by measuring and counting
              - but often too many to count, or things are difficult to measure
        Important to maintain sense of what the numbers mean
        Use your intuition!
The world in numbers

        Exploring the world with numbers
               What is my question?
               What can I count or measure?
               Or what data is already available?
               How do those numbers relate to the question?
The world in numbers

        Exploring the world with numbers
               What is my question?
               What can I count or measure?
               Or what data is already available?
               How do those numbers relate to the question?

        Questions are often complicated (often more so than you first realise)
        How can you break the question down into things you can count or measure?
The world in numbers

        How do you judge an answer?
               How good are the measurements?
               Have we done enough counting?
               Is X different from Y?
The world in numbers

        How do you judge an answer?
               How good are the measurements?
               Have we done enough counting?
               Is X different from Y?

      Often we use probability
      Important in science for judging the value of numbers
Thinking about numbers and probabilities

      Background

         Thinking about the world in terms of numbers and probabilities is
           an important skill.

         This skill can be practised by estimation exercises: You are asked
           to give a rough estimate of a large(-ish) number.

         Solve these without using the internet, just using your awesome
           brain (and that of the person next to you).

         Using a calculator is allowed.
Thinking about numbers and probabilities

      Background

         Thinking about the world in terms of numbers and probabilities is
           an important skill.

         This skill can be practised by estimation exercises: You are asked
           to give a rough estimate of a large(-ish) number.

         Solve these without using the internet, just using your awesome
           brain (and that of the person next to you).

         Using a calculator is allowed.

     Exercise 1: Family

        You share a common ancestor with the person sitting next to you. How long ago
        did that common ancestor live?
Thinking about numbers and probabilities

     Exercise 1: Family

        You share a common ancestor with the person sitting next to you. How long ago
        did that common ancestor live?

          Is the person sitting next to you your brother or sister?
          Do they come from the same part of the country, or the same part of the world?
          Has their family moved?
          How many generations are likely?
          What is the average length of a generation?
Thinking about numbers and probabilities

     Exercise 2: Walking

      How long would it take to walk from Haining to Edinburgh?
Thinking about numbers and probabilities

     Exercise 2: Walking

      How long would it take to walk from Haining to Edinburgh?

          How fast do you walk?
          You, or an average person?
          What is the distance?
          What terrain would you have to cross?
          What else might take time? i.e. sleep, finding food and water
Intuition and Probability

             Objectives for this week
              Start thinking about numbers and probabilities
              Look at probability distributions and how to plot

                 these using histograms
              Use random number generation to simulate data
Your friend the histogram
Your friend the histogram
Your friend the histogram
Histogram bins
Histogram bins
The uniform distribution
The iris dataset
The iris dataset
The iris dataset
The iris dataset
The iris dataset
The iris dataset
The iris dataset
The iris dataset
The Geometric/Exponential distribution
The Geometric/Exponential distribution

                                                                 where does this come from?
                                                                 think about rolling a dice and
                                                                 counting how many rolls it
                                                                 takes to get a six
The Geometric/Exponential distribution
Analysing a neuron

                                      inter-spike interval histogram
Analysing a neuron
Analysing a neuron

                                                         the interesting part of data is often
                                                         how it differs from being random
Any questions?

                                 Talk to each other
                                 Use the discussion board!
                                 Email me duncan.macgregor@ed.ac.uk

               Objectives for this week
                Start thinking about numbers and probabilities
                Look at probability distributions and how to plot

                   these using histograms
                Use random number generation to simulate data



---

# FILE: W03_Sampling_and_Data_Collection.md

# Week 3 — Sampling and Data Collection


---

来源提取文件：`ADS2_Lec_1.3_Sampling_and_Data_Collection.txt`

 ADS2 Lecture 1.3
Sampling and Data

     Collection

              Dr Duncan MacGregor
          duncan.macgregor@ed.ac.uk

                Semester 1, Week 3
                       2026-27
Raise your hand if you love statistics
Is this "study" fair?
Is this "study" fair?

                        Leading question,
                          image, and body
                          language

                        Raising hand is more
                          difficult than not raising
                          hand

                        Survey is non-
                          anonymous

                        Power
                          imbalance/conflict of
                          interest

                        Is this a representative
                          sample?
This lecture is about . . .

       How to sample from a population
       and avoid common types of sampling bias.
Learning Objectives

      After this lecture you should be able to . . .

        Explain the relationship between a population and a sample
        Explain the concept of sampling bias
        Give examples of sampling biases that can occur
        Design data collection procedures that avoid sampling bias
Outline

         1. Samples and populations
         2. Sampling error
         3. Sampling bias
         4. Recognising and avoiding sampling bias
We can only access the population by taking samples . . .
. . . but we want to draw conclusions about the
population
Inferential statistics

We need to draw conclusions about the population from
knowledge of a sample. We do this using inferential statistics.

Examples

Sample estimate               Population parameter

BMI of student volunteers     BMI of all undergraduate
for a study                   students

Neuronal activity of 10 rats  Response of stroke patients
after a learning task         to medication XYZ
Inferential statistics

We need to draw conclusions about the population from
knowledge of a sample. We do this using inferential statistics.

Examples

Sample estimate               Population parameter

BMI of student volunteers     BMI of all undergraduate
for a study                   students

Neuronal activity of 10 rats  Neuronal activity of rats
after a learning task         after a learning task

Response to stroke patients   Response of stroke patients
in one clinical trial to      to medication XYZ
medication XYZ
Sampling example

          Let's sample from a population. What features of the sample will
          be similar/different from the population?
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Sampling example
Outline

         1. Samples and populations
         2. Sampling error
         3. Sampling bias
         4. Recognising and avoiding sampling bias
Sampling error

        Even if sampling is perfectly done, the sample will never exactly
          reflect the population.
Sampling error

        Even if sampling is perfectly done, the sample will never exactly
          reflect the population.

        The difference between sample and population is called sampling
          error
Sampling error

        Even if sampling is perfectly done, the sample will never exactly
          reflect the population.

        The difference between sample and population is called sampling
          error

        ("Error" here means "difference from the true population", not
          "mistake")
Sampling error

        Even if sampling is perfectly done, the sample will never exactly
          reflect the population.

        The difference between sample and population is called sampling
          error

        ("Error" here means "difference from the true population", not
          "mistake")

       How does the sampling error depend on sample size?
Sampling error

        Even if sampling is perfectly done, the sample will never exactly
          reflect the population.

        The difference between sample and population is called sampling
          error

        ("Error" here means "difference from the true population", not
          "mistake")

       How does the sampling error depend on sample size?

       We will talk more about this in week 5!
Outline

         1. Samples and populations
         2. Sampling error
         3. Sampling bias
         4. Recognising and avoiding sampling bias
Sampling bias

     Ideally, a sample is random and each individual in the population has an
     equal probability of being sampled. If this is not the case (i.e. if some parts
     of the population have a higher chance of being sampled than others),
     there is a sampling bias.
Sampling bias - Example

      1948 US presidential elections:

        Thomas E. Dewey against Harry S. Truman
        Chicago Daily Tribune wanted to predict outcome of the vote.
        Telephone poll to find out about voting intentions
Sampling bias - Example

      1948 US presidential elections:

        Thomas E. Dewey against Harry S. Truman
        Chicago Daily Tribune wanted to predict outcome of the vote.
        Telephone poll to find out about voting intentions
Check your understanding!
Check your understanding!

  What is the difference between sampling error and sampling
  bias?
Outline

         1. Samples and populations
         2. Sampling error
         3. Sampling bias
         4. Recognising and avoiding sampling bias
Avoid sampling bias

     Questions to ask

        Who is invited to sign up for the study?
        Where are we looking for our sample?
        How is the sample collected?
        Who/what is included, who/what is excluded?
        How are treatment and control group determined?
        Who might drop out, and why?
Recognising sampling bias

       Prof. Getafix wants to study the prevalence and frequency of drug
       use among young people in Scotland. Here are possible ways of
       collecting a sample:

       1. Calling a local hospital and asking them for records about
           young people who have been admitted because of a drug-
           related health problem.

       2. Standing on a busy square in the city centre, stopping every
           young person who comes by and saying: "Excuse me, I am
           studying drug use. I need volunteers for my study. Do you take
           drugs?"

       3. Putting up a notice on the University Library noticeboard
           asking for volunteers to fill out an anonymous online survey
           about drug use and containing a QR code that people can use
           to complete the survey.

       Which of these methods may result in sampling bias, and why?
       Which method would you choose?
What questions do you have?

     You should now be able to . . .

        Explain the relationship between a population and a sample
        Explain the concept of sampling bias
        Give examples of sampling biases that can occur
        Design data collection procedures that avoid sampling bias
Image credits

           Four students sitting around a table. By Yuuki Guzman and Agoston Tyll (Okinawa Institute of Science and
              Technology), 2015.

           Histograms of a population (n = 106) and randomly drawn samples from it. My own work using RStudio,
              2019. CC BY-SA 3.0.

           President Truman holding a copy of the Chicago Daily Tribune. By Associated Press photo by Byron Rollins,
              Fair use, https://en.wikipedia.org/w/index.php?curid=701015 via Wikimedia Commons.

           Random sample. By Dan Kernler [CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0)], from
              Wikimedia Commons

           Student raising her hand. By Thomas Taylor Hammond (1920-1993) [CC BY-SA 4.0
              (https://creativecommons.org/licenses/by-sa/4.0)], via Wikimedia Commons

           Two students discussing. By Yuuki Guzman (Okinawa Institute of Science and Technology), 2016.



---

# FILE: W04_Sampling_Practical.md

# Week 4 — Sampling and Data Collection (Practical/Tutorial)

> 本周没有独立 lecture；内容在 practical/tutorial 中继续。


---

# FILE: W05_Sampling_Distributions_CLT.md

# Week 5 — Sampling Distributions and the Central Limit Theorem

> 本讲 PDF 为图片型幻灯片，自动文本提取为空。以下为根据课堂幻灯片整理的要点（详见 W1-W15 复习笔记）。

- 正态分布 properties: bell-shaped, symmetric, mean = median = mode; 68–95–99.7 rule.
- Sampling distribution of the mean: repeated samples of size n; centre at μ; spread decreases with n.
- SEM = σ/√n (estimated by s/√n); SD vs SEM.
- CLT: for i.i.d. variables with finite mean/variance, the sampling distribution of the mean tends to Normal as n increases; mean μ, SD σ/√n.
- R: rnorm(), pnorm(), qnorm(), replicate(), hist().

---

## 详细复习笔记

# W5 Sampling Distributions and the Central Limit Theorem（抽样分布与中心极限定理）


## 正态分布与 68–95–99.7 法则   P2–11

本讲目标：理解 sampling distribution（抽样分布）、standard error of the mean（SEM）、normal distribution（正态分布）与 CLT（中心极限定理）。

关键问题：样本均值能否代表总体均值？波动有多大？

正态分布：钟形（bell-shaped）、关于均值对称；mean = median = mode；记作 X ~ N(μ, σ²)。

68–95–99.7 rule：约 68% 落在 μ±1σ，95% 落在 μ±2σ，99.7% 落在 μ±3σ。

【R】rnorm()、pnorm()（如 pnorm(1.96)≈0.975）、qnorm()（qnorm(0.975)≈1.96）。


## 抽样分布（Sampling Distribution）   P12–30

从同一总体重复抽取大小为 n 的样本，记录每次的样本均值 x̄；这些 x̄ 的分布叫 sampling distribution of the mean。

抽样分布的中心在 μ（x̄ 是 μ 的无偏估计 unbiased estimator）；其离散程度比原始总体小。

样本量 n 越大，抽样分布越窄、越集中。


## 均值标准误 SEM 与 SD 的区别   P31–34

【公式】SEM = σ/√n；用样本标准差估计时为 s/√n。σ 越大 SEM 越大；n 越大 SEM 越小（按 √n 缩小）。

SD（standard deviation）衡量数据集中个体值的离散程度；SEM 衡量样本均值估计总体均值的精确度（precision）。

【易错】SD 与 SEM 是不同概念、不同数值；SEM 不是“样本的标准差”。


## 中心极限定理（CLT）   P35–45

CLT：从任意分布（均值、方差有限）中独立抽取 n 个随机变量，当 n 增大时，样本均值（或总和）的抽样分布趋近正态分布。

抽样分布的均值仍为 μ，标准差为 σ/√n；课件引文用“n > 50”作示意，常用粗略经验为 n > 30；偏态很强或重尾时需要更大 n。

【考点】CLT 说的是“样本均值的分布”趋近正态，不是原始数据变成正态；n 增大改变的是抽样分布宽度，不改变中心 μ。


---

# FILE: W06_Hypothesis_Testing.md

# Week 6 — Hypothesis Testing (PPTX text)


---

来源提取文件：`1.6_pptx.txt`


--- Slide 1 ---
ADS2 – LectureHypothesis Testing
Mikael Bjorklund mikael.bjorklund@ed.ac.uk

Based on Dr Duncan MacGregor’s slides
Semester 1, Week 6 
2026-27

--- Slide 2 ---
Why do we need statistical tests?
https://www.ted.com/talks/hans_rosling_shows_the_best_stats_you_ve_ever_seen

--- Slide 3 ---
Why do we need statistical tests?

--- Slide 4 ---
Why do we need statistical tests?
Example:

--- Slide 5 ---
What is wrong, and how do we fix it?
1. Intuition* is useful but is vulnerable to bias and outdated information

2. small samples may differ by chance, so a difference between two means
could be noise (remember previous week’s lecture)

Solution: A more objective, scientific approach!


Form your question and prediction before gathering data
*In this case: Our intuition about the level of child mortality maybe misleading
“Hypothesis”
“testing”
+

--- Slide 6 ---
What is wrong, and how do we fix it?
1. Intuition* is useful but is vulnerable to bias and outdated information

2. small samples may differ by chance, so a difference between two means
could be noise (remember previous week’s lecture)

Solution: A more objective, scientific approach!


Form your question and prediction before gathering data
*In this case: Our intuition about the level of child mortality maybe misleading
“Hypothesis”
“testing”
+
question

what can I measure or count to address question?

what is big or small? form some comparison

formalise your comparison, your prediction

--- Slide 7 ---
The hypothesis testing procedure
Formulate the Null Hypothesis, Alternative Hypothesis.

Design your experiment, choose a significance level and collect data.

Summarise and describe your data, visualise.

Think about what you would expect if Null Hypothesis (H0) was true.

Could your data be explained by the Null Hypothesis? 

Determine the probability of your data given H0.

Interpret your p value and make a decision.

Be aware that hypothesis tests are not perfect.

--- Slide 8 ---
Null and Alternative Hypotheses
Null hypothesis: nothing is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 same as chimpanzees

--- Slide 9 ---
Null and Alternative Hypotheses
Null hypothesis: nothing is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 same as chimpanzees



Alternative hypothesis: something is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 worse than chimpanzees

--- Slide 10 ---
Null and Alternative Hypotheses
Null hypothesis: nothing is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 same as chimpanzees



Alternative hypothesis: something is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 worse than chimpanzees



T-test p < 0.05 => decision: reject null hypothesis
T-test p ≥ 0.05 => decision: fail to reject null hypothesis

--- Slide 11 ---
Statistical models: what are they?
Extract patterns from available data (training data)

Can be used to predict new data (testing data)

--- Slide 12 ---
Statistical models: what are they?
Extract patterns from available data (training data)

Can be used to predict new data (testing data)

Are models all wrong…
    …but some are useful! (George Box)

--- Slide 13 ---
Statistical models: what are they?
Extract patterns from available data (training data)

Can be used to predict new data (testing data)

Are models all wrong…
    …but some are useful! (George Box)

What are their main elements?

The generating process, e.g. y = f(x)

Parameters that control it, e.g.

--- Slide 14 ---
Null and Alternative Hypotheses - formally speaking
Null hypothesis:
no difference between two parameters or a parameter and a constant

Alternative hypothesis:
difference between two parameters or a parameter and a constant



Subtypes of tests

Two-tailed: can be less or more (default)

One-tailed: (need to be justified):

One should be bigger than the other (right tailed)

One should be smaller than the other (left tailed)
-You use your test to decide either to “reject or not to reject H0” 
-You never “accept H0” or “confirm H0”

--- Slide 15 ---
Other examples – null
Null Hypothesis (H0): “Nothing is happening”

The effect of the medication is the same as that of a placebo.

Lack of sleep does not affect cognitive function.

Wildtype mice and FMRP knockout mice show the same level of synaptic activity.

Rates of TB infection have not changed between 1920 and 2010.

--- Slide 16 ---
Other examples – alternative
Null Hypothesis (H0): “Nothing is happening”

The effect of the medication is the same as that of a placebo.

Lack of sleep does not affect cognitive function.

Wildtype mice and FMRP knockout mice show the same level of synaptic activity.

Rates of TB infection have not changed between 1920 and 2010.


Alternative hypothesis (HA): “Something is happening”

The medication has a different effect than a placebo.

Lack of sleep affects cognitive function.

Wildtype mice and FMRP knockout mice show different levels of synaptic activity.

Rates of TB infection changed between 1920 and 2010.

--- Slide 17 ---
Statistical tests: the procedure
Use data obtained from sample(s) to make a decision whether or not to reject the null hypothesis



Swedish students sample (number of correct answers):
2     1     2     2     1     2     1     2     2     1     2     2     1     2     3     2     2     2     2     2

Swedish professors sample:
2     3     2     3     2     3     2     2     2     2     3     2     3     2     3     2     3     2     2     3	

Chimpanzees?
Presumably
50-50!...

--- Slide 18 ---
Example: t-tests
Swedish students sample:
1     2     2     1     2     1     2     2     1     2     2     1     2     3     2     2     2     2     2
mean = 1.8

Swedish professors sample:
3     2     3     2     3     2     2     2     2     3     2     3     2     3     2     3     2     2     3
mean = 2.4	

Chimpanzees?  Presumably 50% chance, mean = 2.5 correct out of 5 questions

Students vs. Professors: p = 7 * 10-4

Students vs. Chimpanzees: p = 9 * 10-6

Professors vs. Chimpanzees: p = 0.38

--- Slide 19 ---
What is a P value?
Probability of observing a value as or more extreme as the one you observed if the null hypothesis were true.


What do we do with it?

Level of significance – convention (no maths or magic!)

p < 0.05: reject the null hypothesis

p > 0.05: cannot reject the null hypothesis (not the same as confirming it!)

--- Slide 20 ---
Quiz: What does p = 0.03 mean? 
	(a) 3% chance H0 is true
	(b) 3% chance of data this extreme if H0 is true

--- Slide 21 ---
Interpreting the p value
With p=0.05 and if H0 is true, you expect such finding 5 times if you
perform test 100 times

Your finding doesn’t suddenly become “true” with p<0.05

P value does NOT tell you how big the effect is

P value does NOT tell about the importance of the findings

--- Slide 22 ---
Different outcomes
 | Something is happening | Nothing is happening
We found something | True positive
(correct) | False positive
(Type 1 error)
We found nothing | False negative
(Type 2 error) | True negative
(correct)
Error here means incorrect conclusion about the null hypothesis.

--- Slide 23 ---
Quiz: A test for cancer identifies a healthy patient which error?	
 Type 1
 Type 2

--- Slide 24 ---
Type 1 and 2 errors
https://i1.wp.com/statisticsbyjim.com/wp-content/uploads/2018/07/TypesErrorHypothesisTests.png?fit=600%2C400
Where should the critical value be?
If you reduce the chance for a false positive, you increase the the chance for a false negative.

It could be better to fail to detect an effect when it exists than conclude an effect exists when it doesn’t. Think about convicting an innocent person (type I error; H0 person is innocent) vs freeing a guilty person (type II error). However, type I error is easier to publish …

--- Slide 25 ---
Critical values and critical regions
Significance level need not always be 0.05!
https://image.slidesharecdn.com/statisticshypothesistesting-130115004420-phpapp02/95/statistics-hypothesis-testing-14-638.jpg?cb=1358210733
Professors vs chimps (p = 0.38): “fail to reject doesn’t mean no difference”
We observed means of 2.4 vs 2.5.

--- Slide 26 ---
Hypothesis Testing Steps
Formulate a hypothesis
Choose a significance level
Calculate the critical value
Calculate the test statistic
Calculate p value

Make a decision
Either reject or not reject the null hypothesis
based on your evidence (data gathered)

Your statistical analysis does not magically make
something “true” or “untrue”


---

# FILE: W07_Getting_Cleaning_Data_and_Text.md

# Week 7 — Getting and Cleaning Data + Working with Text-based Data


---

来源提取文件：`ADS2_Lec_1.7_Getting_and_cleaning_data.txt`

Getting and cleaning data

            Applied Data Sciences 2, week 7
                       Dmytro Shytikov

                                      2026-10-26

                                                dmytroshytikov@intl.zju.edu.cn
Why do we care about cleaning data?

What you imagine a data scientists do:  What data scientists really do:

            www.digitaledge.org                                  www.wini.com

2026-10-26                       dmytroshytikov@intl.zju.edu.cn                2
Data analysis workflow

                                                                               Before you analyze your data, answer these
                                                                               questions:
                                                                                Is your data ready to be analyzed?
                                                                                Is your data ready to be modelled?
                                                                                Is your data ready to be plotted?

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                                                 3
What does it mean  raw data?

Raw data are "raw" if:       Examples:
 No software processed it;   RNA- and RNA-sequencing data;
 No values are modified;     Data from flow cytometry;
 No data are removed;        Data from image analysis;
 No summary available.       HTML data after data mining;
                              Data from observations;
                              etc.

2026-10-26                   dmytroshytikov@intl.zju.edu.cn   4
Why do we need to clean raw data?

I want to make use of my flow cytometry data. But        FSC.H SSC.H FITC.H Other data
there are a few issues:
                                                     1 370669 40987 309        ...
1. The data are not summarized;
                                                     2 4007789 289260 3751     ...
2. From the current output, you get no valuable
      information;                                   3 1827661 613884 5290     ...

3. You need to process it to get anything valuable.  4 7669807 727412 9280     ...

                                                     5 1228843 229826 3162     ...

                                                     6 1315640 289438 6748     ...

                                                     7 1799229 99692 1558      ...

                                                     8 12735706 1892834 17371  ...

                                                     9 4009833 400802 2410     ...

                                                     10  ...  ... ...          ...

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                              5
Can these data be analyzed?

> library("tidyr")
> data("who2")
> who2 = as.data.frame(who2)
> # Dimensions of our table
> dim(who2)

[1] 7240 58

> # A few last rows of our table
> head(who2[who2$country == "Canada", 1:8])

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12          54             75               83  100  108

1230 Canada 1981  8           49             61               64  87   103

1231 Canada 1982  6           52             66               69  90   91

1232 Canada 1983  9           47             63               62  90   92

1233 Canada 1984  3           44             75               58  68   83

1234 Canada 1985  11          42             70               59  77   81

2026-10-26                    dmytroshytikov@intl.zju.edu.cn                         6
"Dirty" data is a problem

The data may not be analyzed easily due to:  > head(who2[who2$country == "Canada",
 Special characters where not needed;       1:4], 10)
 Use of the wrong data structures;
 Duplicated rows;                           country year sp_m_014 sp_m_1524
 Misspelling;
 White spaces;                              1229 Canada 1980  12  54
 Missing data;
 Zeroes instead of NULL or NA values;       1230 Canada 1981  8   49
 Other inaccuracies;
 Poor structure.                            1231 Canada 1982  6   52

                                             1232 Canada 1983  9   47

                                             1233 Canada 1984  3   44

                                             1234 Canada 1985  11  42

                                             1235 Canada 1986  9   58

                                             1236 Canada 1987  9   40

                                             1237 Canada 1988  4   43

                                             1238 Canada 1989  10  45

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                          7
What data scientists really do:

They take these dirty and messy data:   And make it clean and tidy:
 Special characters where not needed;   Free of duplicate rows/values
 Use of the wrong data structures;      Error-free (e.g. free of misspellings)
 Duplicated rows;                       Relevant (e.g. free of special characters)
 Misspelling;                           The appropriate data type for analysis
 White spaces;                          Free of outliers (or only contain outliers that have
 Missing data;
 Zeroes instead of NULL or NA values;     been identified/understood)
 Other inaccuracies;                    Follows a "tidy data" structure.
 Poor structure.

2026-10-26                              dmytroshytikov@intl.zju.edu.cn                          8
Learning objectives

1. Describe features of tidy data and explain advantages of tidy datasets
2. Explain the process of cleaning data
3. Describe ways of handling different data types and data structures in R
4. Introduce the key data cleaning tools: tidyverse package and its elements

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                    9
TIDY DATA

2026-10-26  dmytroshytikov@intl.zju.edu.cn  10
Wide data format

            R for Data Science, 2017

2026-10-26  dmytroshytikov@intl.zju.edu.cn  11
Long data format

            R for Data Science, 2017

2026-10-26  dmytroshytikov@intl.zju.edu.cn  12
Tidy data: main features

            R for Data Science, 2017

2026-10-26  dmytroshytikov@intl.zju.edu.cn  13
Tidy data: advantages

> head(who2[who2$country == "Canada", 1:8], 10)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12  54  75                          83  100  108

1230 Canada 1981  8   49  61                          64  87   103

1231 Canada 1982  6   52  66                          69  90   91

1232 Canada 1983  9   47  63                          62  90   92

1233 Canada 1984  3   44  75                          58  68   83

1234 Canada 1985  11  42  70                          59  77   81

1235 Canada 1986  9   58  73                          62  59   73

1236 Canada 1987  9   40  71                          60  49   64

1237 Canada 1988  4   43  73                          62  52   68

1238 Canada 1989  10  45  56                          60  54   62

2026-10-26            dmytroshytikov@intl.zju.edu.cn                                 14
Tidy data: advantages

 Easy to handle                                      > # ...Some data cleaning magic ...
                                                      > head(tidy_canada, 10)
 Clear and intuitive format
                                                      country year Form Sex Age Cases
 Easily portable between different platforms (R? MS
   Excel? Python? gawk? Anything else?)               1 Canada 2001 sp m 014  6

                                                      2 Canada 2002 sp m 014  0

                                                      3 Canada 2003 sp m 014  1

                                                      4 Canada 2004 sp m 014  2

                                                      5 Canada 2005 sp m 014  3

                                                      6 Canada 2006 sp m 014  2

                                                      7 Canada 2007 sp m 014  5

                                                      8 Canada 2008 sp m 014  2

                                                      9 Canada 2009 sp m 014  2

                                                      10 Canada 2001 sp m 1524 24

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                 15
DATA CLEANING

2026-10-26  dmytroshytikov@intl.zju.edu.cn  16
The key steps of data cleaning

                                                                               The key steps of the data cleaning:
                                                                                Screen: Check the data set systematically
                                                                                Diagnose: Find out the nature of the problem.
                                                                                Treat: Delete, edit, or leave the data as it is.
                                                                                Document: Comment on each step to make sure

                                                                                   you will not forget the reason of the action and the
                                                                                   original state.

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                                                               17
The key steps of data cleaning:
Screening

                                                                               Possible signs of the bad data:

                                                                                Lack of data: Some columns/rows have fewer
                                                                                   values. Why?

                                                                                Excess of data: Some rows are duplicated or
                                                                                   include more values than it should be. Were some
                                                                                   rows duplicated? Were there some additional values
                                                                                   added?

                                                                                Outliers: Some values are far beyond the limits of
                                                                                   the data. An error is possible.

                                                                                Strange patterns of data or results: The results
                                                                                   look quite weird. Was there an error or falsification?

2026-10-26  dmytroshytikov@intl.zju.edu.cn  18
The key steps of data cleaning:
Diagnosis

                                                                               Possible reasons of the bad data:

                                                                                Missing data: Some answers were not recorded or
                                                                                   test subjects were lost for the follow-up (dropped out
                                                                                   from the study).

                                                                                Errors or typos: Errors can always take place.

                                                                                No error: The value is strange, but is actually valid.
                                                                                   The researcher has to accept it.

2026-10-26  dmytroshytikov@intl.zju.edu.cn  19
The key steps of data cleaning:
Treatment

                                                                               Possible actions to take:

                                                                                Leave as it is: Consider not changing anything. The
                                                                                   larger the sample size is, the less influencing the
                                                                                   suspect observation is.

                                                                                Correct it: You may change the value if you have
                                                                                   figured out the source of the problem (for example,
                                                                                   clear typos).

                                                                                Delete it: It may be reasonable to get rid of the
                                                                                   suspect values. But which one to discard? And is
                                                                                   there a really good reason for it? Avoid cherry
                                                                                   picking!

                                                                                Repeat the measurement.

2026-10-26  dmytroshytikov@intl.zju.edu.cn  20
The key steps of data cleaning:
Documenting

                                                                               Important principles of documenting your data
                                                                               cleaning:

                                                                                Clearly document the data cleaning process.

                                                                                Keep track of all changes. Create some sort of a
                                                                                   change log with all the relevant information about
                                                                                   where changes were introduced:
                                                                                      Table;
                                                                                      Column, row;
                                                                                      Date changed -> Changed by;
                                                                                      Old value -> New value;
                                                                                      Comments.

                                                                                Document which procedures were done, by
                                                                                   whom, why, and how many responses were
                                                                                   affected.

                                                                                This information must be accessible by you and
                                                                                   by those with whom you share your data.

2026-10-26  dmytroshytikov@intl.zju.edu.cn  21
HANDLING DATA IN R

2026-10-26  dmytroshytikov@intl.zju.edu.cn  22
Working with data frames in R

> head(who2[who2$country == "Canada", 1:8], 10)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12  54  75                          83  100  108

1230 Canada 1981  8   49  61                          64  87   103

1231 Canada 1982  6   52  66                          69  90   91

1232 Canada 1983  9   47  63                          62  90   92

1233 Canada 1984  3   44  75                          58  68   83

1234 Canada 1985  11  42  70                          59  77   81

1235 Canada 1986  9   58  73                          62  59   73

1236 Canada 1987  9   40  71                          60  49   64

1237 Canada 1988  4   43  73                          62  52   68

1238 Canada 1989  10  45  56                          60  54   62

2026-10-26            dmytroshytikov@intl.zju.edu.cn                                 23
Checking the structure of the data frame

> str(who2) # The actual output was truncated by me

'data.frame': 7240 obs. of 58 variables:

$ country : chr "Afghanistan" "Afghanistan" "Afghanistan" "Afghanistan" ...

$ year      : num 1980 1981 1982 1983 1984 ...

$ sp_m_014 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_1524 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_2534 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_3544 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_4554 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_5564 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_65 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_f_014 : num NA NA NA NA NA NA NA NA NA NA ...

...

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                   24
Other useful commands

   > dim(who2)
   [1] 7240 58
   > anyNA(who2)
   [1] TRUE
   > anyDuplicated(who2)
   [1] 0
   head(who2)
   tail(who2)
   attributes(who2)
   dimnames(who2)
   names(who2)
   colnames(who2)
And many others...

2026-10-26  dmytroshytikov@intl.zju.edu.cn  25
CLEANING DATA IN R:
tidyverse and related

packages

2026-10-26  dmytroshytikov@intl.zju.edu.cn  26
tidyverse and friends

> library(tidyverse)

 Attaching core tidyverse packages  tidyverse 2.0.0 

dplyr       1.1.4     readr  2.1.5

forcats 1.0.0         stringr 1.5.1

ggplot2 3.5.0         tibble 3.2.1

lubridate 1.9.3       tidyr  1.3.1

purrr       1.0.2

 Conflicts  tidyverse_conflicts() 

dplyr::filter() masks stats::filter()

dplyr::lag() masks stats::lag()

   Use the conflicted package (<http://conflicted.r-lib.org/>) to force all
conflicts to become errors

2026-10-26                   dmytroshytikov@intl.zju.edu.cn                  27
Cleaning data in R with dplyr

Subsetting tables in R                   Modifying tables in R
   tibble(), as_tibble()                    mutate(dataframe, new_variable =
   select(dataframe, variables)             your_code)
   relocate(dataframe, variables)           transmute()
   rename(dataframe, variables)
   filter(dataframe, variable == value)     arrange(dataframe, variable_to_arrange)
   slice(dataframe, rows)                   group_by(dataframe, grouping_variable)

                                            summarise(dataframe, summary_stat =
                                            your_code)

                                         Pipe operator  %>%

2026-10-26  dmytroshytikov@intl.zju.edu.cn  28
Subsetting data frames in R

> head(who2[who2$country == "Canada", 1:8], 8)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12  54  75                          83  100  108

1230 Canada 1981  8   49  61                          64  87   103

1231 Canada 1982  6   52  66                          69  90   91

1232 Canada 1983  9   47  63                          62  90   92

1233 Canada 1984  3   44  75                          58  68   83

1234 Canada 1985  11  42  70                          59  77   81

1235 Canada 1986  9   58  73                          62  59   73

1236 Canada 1987  9   40  71                          60  49   64

2026-10-26            dmytroshytikov@intl.zju.edu.cn                                 29
Subsetting data frames in R

> head(who2[who2$country == "Canada", 1:8], 8)

> who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, 1:8][1:8, ]

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1250 Canada 2001  6  24  49                          56  40  22

1251 Canada 2002  0  25  34                          50  34  27

1252 Canada 2003  1  26  36                          37  32  21

1253 Canada 2004  2  25  34                          38  32  31

1254 Canada 2005  3  37  45                          44  40  20

1255 Canada 2006  2  34  34                          33  42  26

1256 Canada 2007  5  31  41                          51  50  35

1257 Canada 2008  2  39  36                          49  53  38

2026-10-26           dmytroshytikov@intl.zju.edu.cn                                  30
Using pipes while working with data
frames

Our original code to subset who2:
   who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, 1:8][1:5, ]

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                           31
Using pipes while working with data
frames

Our original code to subset who2:
   who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, 1:8][1:5, ]

Using tidyverse instead:

> who2 %>%
+ filter(country == "Canada", year > 2000, year < 2010) %>%
+ select(1:8) %>%
+ slice(1:5)

country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1 Canada 2001             6  24  49                          56  40  22

2 Canada 2002             0  25  34                          50  34  27

3 Canada 2003             1  26  36                          37  32  21

4 Canada 2004             2  25  34                          38  32  31

5 Canada 2005             3  37  45                          44  40  20

2026-10-26                   dmytroshytikov@intl.zju.edu.cn                          32
Reshaping dirty data with tidyr

> canada <- who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, ]
> head(canada[, 1:8], 8)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1250 Canada 2001  6  24  49                          56  40  22

1251 Canada 2002  0  25  34                          50  34  27

1252 Canada 2003  1  26  36                          37  32  21

1253 Canada 2004  2  25  34                          38  32  31

1254 Canada 2005  3  37  45                          44  40  20

1255 Canada 2006  2  34  34                          33  42  26

1256 Canada 2007  5  31  41                          51  50  35

1257 Canada 2008  2  39  36                          49  53  38

2026-10-26           dmytroshytikov@intl.zju.edu.cn                                  33
Reshaping dirty data with tidyr

> reshaped_canada <- gather(data = canada, key = "Group", value = "Cases",
3:ncol(canada))
> head(reshaped_canada, 8)

country year Group Cases

1 Canada 2001 sp_m_014  6

2 Canada 2002 sp_m_014  0

3 Canada 2003 sp_m_014  1

4 Canada 2004 sp_m_014  2

5 Canada 2005 sp_m_014  3

6 Canada 2006 sp_m_014  2

7 Canada 2007 sp_m_014  5

8 Canada 2008 sp_m_014  2

2026-10-26                 dmytroshytikov@intl.zju.edu.cn                   34
Splitting columns with tidyr

> tidy_canada <- separate(data = reshaped_canada, col = "Group", into = c("Form",
"Sex", "Age"), sep = "_")
> head(tidy_canada, 8)

country year Form Sex Age Cases

1 Canada 2001 sp m 014  6

2 Canada 2002 sp m 014  0

3 Canada 2003 sp m 014  1

4 Canada 2004 sp m 014  2

5 Canada 2005 sp m 014  3

6 Canada 2006 sp m 014  2

7 Canada 2007 sp m 014  5

8 Canada 2008 sp m 014  2

2026-10-26              dmytroshytikov@intl.zju.edu.cn                             35
Subsetting and reshaping your data
further

   > tidy_canada_2000 <- tidy_canada %>% filter(Form == "sp", Age == "2534") %>%
   select(1,2,4,6)
   > head(tidy_canada_2000, 4)

       country year Sex Cases
   1 Canada 2001 m 49
   2 Canada 2002 m 34
   3 Canada 2003 m 36
   4 Canada 2004 m 34

> spread(data = tidy_canada_2000, key = "year", value = "Cases")
   country Sex 2001 2002 2003 2004 2005 2006 2007 2008 2009

1 Canada f 41 31 28 55 40 30 33 39 39
2 Canada m 49 34 36 34 45 34 41 36 41

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                        36
FINAL REMARKS

2026-10-26  dmytroshytikov@intl.zju.edu.cn  37
Conclusions

By now, you should
1. Know the criteria of the tidy data.
2. Know how to clean data.
3. Be aware of different ways how to handle data in R.
4. Be informed about the tidyverse package.

2026-10-26  dmytroshytikov@intl.zju.edu.cn              38
THANK YOU FOR
ATTENTION

2026-10-26  dmytroshytikov@intl.zju.edu.cn  39
References and further reading

The presentation is adapted from Prof. Xianghua Li's slides.

Further reading
 library(swirl) is an R package for self-learning. Try the Exploratory data analysis course
 Wickham H. Tidy data. J Stat Softw [Internet]. 2014;59(10). Available from:

   http://dx.doi.org/10.18637/jss.v059.i10
 Wickham H. Ggplot2: Elegant graphics for data analysis. 2nd ed. Cham, Switzerland: Springer International

   Publishing; 2016.
 A useful R package for cleaning big data is data.table.

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                                   40



---

来源提取文件：`ADS2_Lec_1.7_Working_with_text-based_data.txt`

Working with text-based data

                 Applied Data Science 2, week 7
                            Dmytro Shytikov

                                            2026-10-29

                                                         dmytroshytikov@intl.zju.edu.cn
Lecture outline

 Learn how to work with different types of data:
      Character strings
      Dates and times
      Factors

 Learn how to use numbers for grouping

2026-10-29  dmytroshytikov@intl.zju.edu.cn         2
WORKING WITH
CHARACTER STRINGS

2026-10-29  dmytroshytikov@intl.zju.edu.cn  3
Text values as a separate type of data

Anything between two " or ' is a text string: "Text string", 'It is also text'.
Without these marks, text data can only survive as special or logical values.

   > char_value <- "This is a proper text string"
   > char_value
   [1] "This is a proper text string"
   > wrong_var <- I hoped it would be treated as a character string too. Do I ask too
   much?
   > wrong_var
   Error in parse(text = input): <text>:1:16: unexpected symbol
   1: wrong_var <- I hoped

                                      ^

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                             4
Properties of the character strings

   > 15 == "15"
   [1] TRUE
   > class(15)
   [1] "numeric"
   > class("15")
   [1] "character"
   > 15 + 2
   [1] 17
   > "15" + 2
   Error in "15" + 2: non-numeric argument to binary operator

2026-10-29  dmytroshytikov@intl.zju.edu.cn                     5
Where do character variables appear?

In your code:
   > files_in_the_dir <- dir()
   > class(files_in_the_dir)
   [1] "character"
   > head(files_in_the_dir, 3)
   [1] "2023_ADS2_Week7_for_instructors.Rmd"
   [2] "2023_Rdata_diamonds_samples100_mdf_corrected.csv"
   [3] "2023_Rdata_diamonds_samples100_mdf_original_old.csv"
   > my_data <- files_in_the_dir[endsWith(x = files_in_the_dir, suffix = "csv")]
   > head(my_data, 2)
   [1] "2023_Rdata_diamonds_samples100_mdf_corrected.csv"
   [2] "2023_Rdata_diamonds_samples100_mdf_original_old.csv"
   > read.csv(file = my_data)

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                        6
Where do character variables appear?

As your data:
   > dna_seq <- readLines(con = "gapdh.txt")
   > head(dna_seq, 3)
   [1] ">NM_001289746.2 Homo sapiens glyceraldehyde-3-phosphate dehydrogenase
   (GAPDH), transcript variant 4, mRNA"
   [2] "GCTCTCTGCTCCTCCTGTTCGACAGTCAGCCGCATCTTCTTTTGCGTCGCCAGGTGAAGACGGGCGGAGA"
   [3] "GAAACCCGGGAGGCTAGGGACGGCCTGAAGGCGGCAGGGGCGGGCGCAGGCCGGATGTGTTCGCGCCGCT"
   > length(dna_seq)
   [1] 23
   > dna_seq <- dna_seq[-1]

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                       7
Basic manipulations with character
variables

   > # Merge the sequences
   > dna_seq_combined <- paste(dna_seq, collapse = "")
   > nchar(dna_seq_combined)

   [1] 1525

   > # Splitting the sequence
   > dna_seq_split <- strsplit(x = dna_seq_combined, split = "") %>%
   + unlist()
   > head(dna_seq_split)

   [1] "G" "C" "T" "C" "T" "C"

   > table(dna_seq_split)

   dna_seq_split

       ACGT

   326 455 446 298

2026-10-29  dmytroshytikov@intl.zju.edu.cn                            8
Pattern matching

   > gregexpr(pattern = "A[TU]G", text = dna_seq_combined) # Detect the pattern
   [[1]]

     [1] 125 192 210 317 417 443 452 462 474 486 525 582 629 696 704
   [16] 713 726 735 762 810 839 852 882 909 1007 1080 1083 1257 1298 1307
   [31] 1444 1492
   attr(,"match.length")

     [1] 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3
   attr(,"index.type")
   [1] "chars"
   attr(,"useBytes")
   [1] TRUE

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                       9
Splitting a string and substituting patterns

> # Create a simple character vector
> gapdh_fragment <- "atggggaaggtgaag" %>% toupper()
> gapdh_fragment

[1] "ATGGGGAAGGTGAAG"

> # Split the sequence into codons
> triplets <- substring(
+ text = gapdh_fragment,
+ first = seq(1, nchar(gapdh_fragment) - 2, 3),
+ last = seq(3, nchar(gapdh_fragment), 3)
+)
> triplets

[1] "ATG" "GGG" "AAG" "GTG" "AAG"

> # Substitute triplets with the corresponding aminoacid

> gsub(pattern = "^ATG",

+           replacement = "M",

+           x = triplets) # Substitute a fragment

[1] "M" "GGG" "AAG" "GTG" "AAG"

2026-10-29                      dmytroshytikov@intl.zju.edu.cn  10
Patterns and special characters

 What does grep() do?
 What is ^A[UT]G?

2026-10-29  dmytroshytikov@intl.zju.edu.cn  11
Patterns and special characters

 What does grep() do?
 What is ^A[UT]G?
grep() stands for "Global Regular Expression Print". It looks for a pattern we provide.
Here, it starts with A, U or T, and G. These symbols are regular expressions.

Note: the stringr package has many nice functions to work with text. Read ("Basic matches," n.d.) for details.

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                                      12
Escape characters in action

Some characters have several meanings for your computer (see "What is an Escape Sequence?" n.d. for details):

> writeLines("I write text as normal. Then, I add a line break\n\nand continue
writing from the new line\nnot\t\tbreaking the whole\rcommand.")

I write text as normal. Then, I add a line break

and continue writing from the new line

not         breaking the wholecommand.

Try and to incorporate other escape sequences into your string yourself. For example, write
writeLines("Then, I want to delete some characters now\b\b\band continue writing.")
and see what happens.

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                   13
Escape characters in action

   par(mai = c(0.5, 0.4, 0.4, 0.1))
   layout(1:2)

   plot(..., main = "Title as it is.")

   # I added \n in the middle of the
   string
   plot(..., main = "We can break\na very
   long string.")

2026-10-29  dmytroshytikov@intl.zju.edu.cn  14
Handling strings

2026-10-29        dmytroshytikov@intl.zju.edu.cn  15
WORKING WITH DATES

2026-10-29  dmytroshytikov@intl.zju.edu.cn  16
The key properties of dates

   > today_is <- Sys.Date()
   > # How does it look?
   > today_is # Values separated by certain signs

   [1] "2025-10-28"

   > # What are the properties of this object?
   > class(today_is)

   [1] "Date"

   > str(today_is)

     Date[1:1], format: "2025-10-28"

   # What will happen if...
   today_is - 10
   as.character(today_is) - 10

R works with Unix time stamps (read about the UNIX time and how to work with dates in R in ("Convert UNIX
Timestamp to Date Object in R (2 Examples) Epoch Time," n.d.; Learn, 2020)).

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                                 17
Creating dates in R

By using certain functions   Converting a text string into the date
   > Sys.Date()                 > certain_date <- "2025-01-01"
   [1] "2025-10-28"             > certain_date
   > class(Sys.Date())          [1] "2025-01-01"
   [1] "Date"                   > class(certain_date)
   > today_is <- Sys.Date()     [1] "character"
   > today_is
   [1] "2025-10-28"             > certain_date <- as.Date(certain_date)
                                > class(certain_date)
                                [1] "Date"

2026-10-29                   dmytroshytikov@intl.zju.edu.cn  18
Working with dates

Add / subtract / compare:
   > # subtract a number
   > today_is
   [1] "2025-10-28"
   > today_is - 10
   [1] "2025-10-18"
   > # difference between two dates
   > Beginning2024 <- as.Date("2024-09-01")
   > today_is - Beginning2024
   Time difference of 422 days
   > # Converting the difference between two dates to numeric data
   > as.numeric(difftime(today_is, Beginning2024))
   [1] 422

2026-10-29  dmytroshytikov@intl.zju.edu.cn                          19
Reformatting dates

The default format is Year-month-date  Using a non-default date format
                                          > certain_date_3 <- "01/01/25"
   > # What if we have a different        > certain_date_3 <-
   separator                              as.Date(certain_date_3)
   > certain_date_2 <- "2025/01/01"       > certain_date_3
   > class(certain_date_2)                [1] "0001-01-25"
                                          > certain_date_3 - Sys.Date()
   [1] "character"                        Time difference of -739527 days
                                          > as.Date("01/01/25", format =
   > certain_date_2                       "%d/%m/%y")
                                          [1] "2025-01-01"
   [1] "2025/01/01"
                                       The available date formats can be obtained from the
   > certain_date_2 <-                 help file of the strptime() function.
   as.Date(certain_date_2)
   > class(certain_date_2)

   [1] "Date"

   > certain_date_2

   [1] "2025-01-01"

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                  20
WORKING WITH FACTORS

2026-10-29  dmytroshytikov@intl.zju.edu.cn  21
Properties of factors

> x <- factor(c("WT", "WT", "KO", "WT", "KO", "Het", "neither"),

+           levels = c("WT", "Het", "KO"),

+           ordered = T)

>x

[1] WT WT KO WT KO Het <NA>

Levels: WT < Het < KO

2026-10-29                dmytroshytikov@intl.zju.edu.cn          22
Properties of factors

> x <- factor(c("WT", "WT", "KO", "WT", "KO", "Het", "neither"),

+            levels = c("WT", "Het", "KO"),

+            ordered = T)

>x

[1] WT WT KO WT KO Het <NA>

Levels: WT < Het < KO

> length(x)

[1] 7

> # See the underlying representation of the factor
> unclass(x)

[1] 1 1 3 1 3 2 NA

attr(,"levels")

[1] "WT" "Het" "KO"

2026-10-29                 dmytroshytikov@intl.zju.edu.cn         23
Factors can help because they...

 Are better for your code in R

 Allow a more intuitive grouping of your data

 Allow an easier and more intuitive data visualization

   boxplot(
       count ~ spray,
       InsectSprays,
       ...

   )
   InsectSprays$spray <- factor(

       InsectSprays$spray,
       levels = c("F", "A", "B", "C", "E"),
       ordered = T
   )
   boxplot(
       count ~ spray,
       InsectSprays,
       ...
   )

2026-10-29  dmytroshytikov@intl.zju.edu.cn               24
Numbers as grouping variables

> blood_glucose <- round(rnorm(n = 100, mean = 6, sd = 1), 2)
> head(blood_glucose, 10) # Show the first 10 elements

 [1] 5.57 4.95 4.41 5.80 4.83 4.79 4.24 7.01 5.59 5.76

> group_data <- cut(
+ blood_glucose,
+ breaks = quantile(blood_glucose, c(0, .2, .4, .6, 0.8, 1)), # split the data
into categories
+ labels = c("Q1", "Q2", "Q3", "Q4", "Q5"), # Provide names for the categories
+ include.lowest = TRUE
+)
>
> head(group_data, 10)

 [1] Q3 Q2 Q1 Q3 Q1 Q1 Q1 Q5 Q3 Q3

Levels: Q1 Q2 Q3 Q4 Q5

> blood_glucose[group_data == "Q5"][1:10]

 [1] 7.01 6.82 7.34 7.74 7.22 8.45 7.43 6.97 7.15 7.79

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                      25
FINAL REMARKS

2026-10-29  dmytroshytikov@intl.zju.edu.cn  26
Conclusions

Now, you should understand:
 how to work with character data;
 how to deal with dates;
 how to use factors;
 how to group your data using factors.

2026-10-29                               dmytroshytikov@intl.zju.edu.cn  27
THANK YOU FOR
ATTENTION!

2026-10-29  dmytroshytikov@intl.zju.edu.cn  28
Further reading

Basic matches, n.d.
Convert UNIX Timestamp to Date Object in R (2 Examples) Epoch Time, n.d.
Fhnuzoag, 2012. Answer to "Difference between as.POSIXct/as.POSIXlt and strptime for converting character
vectors to POSIXct/POSIXlt". Stack Overflow.
kuong, 2016. Answer to "Difference between as.POSIXct/as.POSIXlt and strptime for converting character vectors
to POSIXct/POSIXlt". Stack Overflow.
Learn, R.A.B.-E.D., 2020. A Comprehensive Introduction to Handling Date & Time in R R-bloggers.
What is an Escape Sequence?, n.d. Computer Hope.
What Is Unix Timestamp, n.d.

2026-10-29  dmytroshytikov@intl.zju.edu.cn  29



---

# FILE: W08_Data_Visualisation.md

# Week 8 — Data Visualisation in R


---

来源提取文件：`ADS2_Lec_1.8_Data_Visualisation_in_R.txt`

Data visualisation in R

Nicola Roman - nicola.romano@ed.ac.uk
Based on slides by Dmytro Shytikov and Chaochen Wang

                                                                                                                                                                                                            1 of 41
Learning objectives

   By the end of this lecture you should be able to:
        Make and customise plots with base graphics and ggplot2
        Choose a plot that suits your data, and spot misleading ones
        Deal with skewed data, overplotting and several groups
        Pick colourblind-safe colours and export figures properly

                                                                                                                                                                                                                     2 of 41
Why visualise data?
Good visuals help you

   1. Present data
       Large data sets in a
       limited space

   2. Provide more information
       Counts, distribution,
       trends, irregularities

   3. Tell a story
       Relationships, interesting
       regions, decisions

                                                                                          Harris J, Greensword L. What Just Happened. Poster, joint 3rd place, World Data Visualization Prize 2023.
                                                                                          Information is Beautiful / World Government Summit.
                                                                                          https://informationisbeautiful.net/2023/the- winners-of- the-world- dataviz-prize- 2023/

                                                                                                                                                                                                     3 of 41
Features of good data visualisation

           Make the design fit the data, not the other way around
           Don't manipulate the data to make it fit your argument
           Show the data: individual points whenever n is small
           Label axes with units; keep text readable
           Cite the sources of your data
           Use colourblind-safe colours
           Tell a story from the data

                                                                                                                                                                                                                     4 of 41
Choosing a plot

                 Question                                    Plot
                 Distribution of one continuous variable     histogram, density
                 Continuous variable across groups, small n  points + summary
                 Continuous variable across groups, large n  boxplot, violin
                 Two continuous variables                    scatter plot
                 Large number of points                      transparency, binning
                 Counts or proportions of categories         bar chart

Skewed data (concentrations, counts)? Consider a log scale.

                                                                                    5 of 41
Charts that mislead

           Truncated axes on bar charts exaggerate differences
           Bars of means alone hide n, spread and outliers
           Pie charts: angles and areas are hard to compare; use a bar or dot plot
           Dual y-axes invite spurious relationships
           3D effects and rainbow palettes distort perception
           ...

                                                                                                                                                                                                                     6 of 41
Same data, different impression

                                                                                                                                                                                                                      7 of 41
Same data, different impression

                                                                                                                                                                                                                      7 of 41
Same data, different impression

                                                                                                                                                                                                                      7 of 41
Plotting systems in R

           base graphics (graphics): draw on a canvas step by step
           ggplot2: build a plot from layers of a "grammar of graphics"
           Other systems exist (lattice, plotly, plot3D), not covered here
      We use one data set throughout, so you can compare the two systems directly. You can download
      the data from Learn to try the examples yourself!

                                                                                                                                                                                                                     8 of 41
Base graphics
Our data: a simulated patient cohort
      We simulate a cohort of patients with different severity of inflammation
           3000 simulated patients
           Age, sex, and BMI + inflammation severity (Control > Mild > Moderate > Severe > Critical)
           Biomarkers: IL-6 (pg/mL), CRP (mg/L), TNF (pg/mL)
         cohort <- read.csv("inflammation.csv")

                                                                                                                                                                                                                     9 of 41
Our data: a simulated patient cohort
      We simulate a cohort of patients with different severity of inflammation
           3000 simulated patients
           Age, sex, and BMI + inflammation severity (Control > Mild > Moderate > Severe > Critical)
           Biomarkers: IL-6 (pg/mL), CRP (mg/L), TNF (pg/mL)
         cohort <- read.csv("inflammation.csv")
         cohort$severity <- factor(cohort$severity,
         levels = c("Control", "Mild", "Moderate", "Severe", "Critical"))

                                                                                                                                                                                                                     9 of 41
Our data: a simulated patient cohort

We simulate a cohort of patients with different severity of inflammation

    3000 simulated patients
    Age, sex, and BMI + inflammation severity (Control > Mild > Moderate > Severe > Critical)
    Biomarkers: IL-6 (pg/mL), CRP (mg/L), TNF (pg/mL)

cohort <- read.csv("inflammation.csv")

cohort$severity <- factor(cohort$severity,

levels = c("Control", "Mild", "Moderate", "Severe", "Critical"))

head(cohort, 4)

## patient_id age sex bmi severity il6 crp tnf

## 1  P0001 46 M 26.8 Critical 10.53 36.23 15.2

## 2  P0002 53 M 20.7 Critical 12.75 59.21 16.7

## 3  P0003 40 M 22.2 Control 0.34 0.72 5.2

## 4  P0004 67 F 29.1 Severe 8.70 15.14 11.9

dim(cohort)

## [1] 3000 8

                                                                                                9 of 41
Base graphics: plotting step by step

         1. Arrange your data
         2. (optional) Set figure-wide graphical parameters (margins, multiple panels) with par()
         3. Call a major plotting function, e.g. plot(), hist(), boxplot() adding arguments to customise

            the plot
         4. Add objects: lines(), points(), abline(), arrows(), rect()
         5. Adjust axes and annotate: axis(), title(), text(), mtext(), legend()

                                                                                                                                                                                                                    10 of 41
A first scatter plot

       plot(crp ~ il6, data = cohort)
    or, equivalently:

       plot(x = il6, y = crp, data = cohort)
    Defaults work, but:

         skewed data: most points sit in one corner
         axis labels are variable names
         large empty circles as markers make it difficult

          to see individual points
         vertical axis labels are hard to read

                                                            11 of 41
Graphical parameters and labels

       # Set margins: bottom, left, top, right
       par(mar = c(4.5, 4.5, 2, 1))

       plot(crp ~ il6,
          data = cohort,
          xlab = "IL-6 (pg/mL)",
          ylab = "CRP (mg/L)",
          # Plotting parameters
          # see ?par and ?points for details
          pch = 16, # solid circle
          cex = 0.8, # size - default is 1
          las = 1 # make axes labels horizontal

       )

      You can also add a title with main = "...", but it is not really needed here.

                                                                                     12 of 41
Colour by group

       par(mar = c(4.5, 4.5, 2, 1))

       palette <- c("green", "orange", "red",
       "purple", "blue")

       plot(crp ~ il6, data = cohort,
          col = palette[cohort$severity],

       [...]
       )

                                               13 of 41
Colour by group

       par(mar = c(4.5, 4.5, 2, 1))

       palette <- c("green", "orange", "red",
       "purple", "blue")

       plot(crp ~ il6, data = cohort,
          col = palette[cohort$severity],

       [...]
       )

We defined a colour palette manually; R also has built-in palettes, try exploring functions like
hcl.colors, rainbow, blues9 or the Rcolorbrewer package.

Dots are still too clumped to see the colours clearly.

                                                                                                  13 of 41
Use transparency to show density

      We use adjustcolor() to make the points semi-transparent. Dense regions now look darker.
      Smaller points could also help.
       plot(crp ~ il6, data = cohort,
       col = adjustcolor(pal[cohort$severity],
       alpha.f = 0.3),
       [...]
       )

                                                                                                                                                                                                                    14 of 41
Adding a regression line

      plot(...)

      abline(lm(crp ~ il6, data = cohort), lwd = 2)
   Note how we created a linear model with lm() and
   passed it to abline() to draw the line. R
   automatically extracts the intercept and slope from
   the model object, but we could also have passed the
   values directly with abline(a = intercept, b =
   slope).

                                                        15 of 41
Adding a regression line

      plot(...)

      abline(lm(crp ~ il6, data = cohort), lwd = 2)
   Note how we created a linear model with lm() and
   passed it to abline() to draw the line. R
   automatically extracts the intercept and slope from
   the model object, but we could also have passed the
   values directly with abline(a = intercept, b =
   slope).

      A straight line fits poorly: the relationship is curved and the data are skewed.

                                                                                        15 of 41
Log transformation

       plot(crp ~ il6, data = cohort,
          log = "xy",
          [...]

       )

       abline(lm(log10(crp) ~ log10(il6),
                       data = cohort), lwd = 2)

    With log = "xy" the plot coordinates are log10, so
    we fit the model on log10 values.

                                                        16 of 41
Several panels: par(mfrow)

        par(mfrow = c(2, 3), # 2 rows, 3 columns
        mar = c(4, 4, 2, 1))

        lv <- levels(cohort$severity)

        # Loop over the levels
        for (l in lv) {

                                                  17 of 41
Several panels: par(mfrow)

        par(mfrow = c(2, 3), # 2 rows, 3 columns
        mar = c(4, 4, 2, 1))

        lv <- levels(cohort$severity)

        # Loop over the levels
        for (l in lv) {

              sub <- subset(cohort, severity == l)
              plot(crp ~ il6, data = sub, log = "xy",

                      xlim = range(cohort$il6),
                         ylim = range(cohort$crp),

                      ...)

                                                       17 of 41
Several panels: par(mfrow)

par(mfrow = c(2, 3), # 2 rows, 3 columns                                                       17 of 41
mar = c(4, 4, 2, 1))

lv <- levels(cohort$severity)

# Loop over the levels
for (l in lv) {

       sub <- subset(cohort, severity == l)
       plot(crp ~ il6, data = sub, log = "xy",

               xlim = range(cohort$il6),
                  ylim = range(cohort$crp),

               ...)
       abline(lm(log10(crp) ~ log10(il6),

                  data = sub), lwd = 2)
    }

We use the same axis limits in every panel to make the plots comparable. To ensure we see all
points, we set the limits to the range of the whole cohort.

Note I did not use colour to distinguish the groups here: the panels are already separated by
severity and colour would be redundant.
Skewed data: histograms               18 of 41

       par(mfrow = c(1, 2),
       mar = c(4, 4, 2, 1)
       )

       hist(cohort$crp,
          breaks = 50,
          main = "CRP",
          xlab = "CRP (mg/L)",
          col = "black",
          las = 1)

       hist(log10(cohort$crp),
          breaks = 50,
          main = "log10(CRP)",
          xlab = "log10 CRP (mg/L)",
          col = "black",
          las = 1)
Comparing groups: boxplot

      boxplot(crp ~ severity,
         data = cohort,
         log = "y", col = palette,
         xlab = "Severity",
         ylab = "CRP (mg/L)",
         [...]

      )

   Note that points outside the whiskers are
   plotted individually.
   These should not be removed from the data
   set without a good reason.

                                              19 of 41
Comparing groups: boxplot

      boxplot(crp ~ severity,
         data = cohort,
         log = "y", col = palette,
         xlab = "Severity",
         ylab = "CRP (mg/L)",
         [...]

      )

   Note that points outside the whiskers are
   plotted individually.
   These should not be removed from the data
   set without a good reason.

      Fine with many observations per group. What if n is small?

                                                                  19 of 41
Small samples: show every point

                                 par(mar = c(4.5, 4.5, 2, 1))

                                 stripchart(crp ~ severity, data = small,
                                    vertical = TRUE, log = "y",
                                    method = "jitter", jitter = 0.15,
                                    pch = 16,
                                    xlab = "Severity", ylab = "CRP (mg/L)")

                                                                             20 of 41
Small samples: show every point

                                 par(mar = c(4.5, 4.5, 2, 1))

                                 stripchart(crp ~ severity, data = small,
                                    vertical = TRUE, log = "y",
                                    method = "jitter", jitter = 0.15,
                                    pch = 16,
                                    xlab = "Severity", ylab = "CRP (mg/L)")

                                 # Get the median CRP for each severity level
                                 # tapply() applies a function to subsets
                                 # of a vector, defined by a factor
                                 medians <- tapply(small$crp, small$severity,

                                                             median)
                                 points(1:5, medians,

                                       pch = "-", cex = 5, col = "red")

n = 10 per group: show the points and the median (red line).  20 of 41
ggplot2
ggplot2: a layered grammar

      A plot is built from components, added with +:
         1. Data (a data frame)
         2. Aesthetic mapping: which variable goes to x, y, colour, . . .
         3. Geometric objects and statistical transformations
         4. Scales
         5. Facets
        6. Additional modifications: labels, themes

                                                                           21 of 41
ggplot2 needs tidy data

In ggplot you need tidy data: one row per observation, one column per variable. Depending on
what you are plotting, and what you define as "observation", you may need to reshape your data
between wide and long format.

Wide format                                   Long format

patient_id age sex bmi severity il6 crp tnf   patient_id age sex  bmi severity biomarker value

1  P0001 46 M 26.8 Critical 10.53 36.23 15.2  1  P0001 46 M       26.8 Critical il6  10.5

2  P0002 53 M 20.7 Critical 12.75 59.21 16.7  2  P0001 46 M       26.8 Critical crp  36.2

3  P0003 40 M 22.2 Control 0.34 0.72 5.2      3  P0001 46 M       26.8 Critical tnf  15.2

4  P0004 67 F 29.1 Severe 8.70 15.14 11.9     4  P0002 53 M       20.7 Critical il6  12.8

5  P0005 43 M 25.5 Moderate 6.14 8.64 24.1    5  P0002 53 M       20.7 Critical crp  59.2

6  P0006 60 F 24.8  Mild 3.46 3.11 29.4       6  P0002 53 M       20.7 Critical tnf  16.7

                                                                                                22 of 41
Wide to long with pivot_longer()

         library(tidyr)

         long <- pivot_longer(cohort,
            cols = c(il6, crp, tnf),
            names_to = "biomarker",
            values_to = "value")

      We can use pivot_longer() to convert from wide to long format. We can also use pivot_wider()
      to go back to wide format.
      These functions are part of the tidyverse package, you can see some good introductions to it
      here:
      Data Processing with Tidyverse by Dr Jill Mackay at the University of Edinburgh:
      https://open.ed.ac.uk/data-processing-with-tidyverse/
      And, the R for Data Science book: https://r4ds.hadley.nz/

                                                                                                                                                                                                                    23 of 41
Building a plot layer by layer: points

       g <- ggplot(data = cohort,
          mapping = aes(x = il6, y = crp,
          colour = severity))

                                           24 of 41
Building a plot layer by layer: points

       g <- ggplot(data = cohort,
          mapping = aes(x = il6, y = crp,
          colour = severity))

       g1 <- g +
          geom_point(size = 1, alpha = 0.3)

       print(g1)

      We use geom_point() to add points. The aesthetics (e.g. color) are inherited from the mapping in
      ggplot().

                                                                                                                                                                                                                    24 of 41
Building a plot layer by layer: smooth

       g2 <- g1 +
          geom_smooth(method = "lm",
          formula = y ~ x)

       print(g2)

      Because we have a colour mapping, geom_smooth() fits one regression line per severity group
      automatically!
      Note how the legend is updated (automatically) to include the smooth lines.

                                                                                                                                                                                                                    25 of 41
Building a plot layer by layer: scales

       g3 <- g2 +
          scale_x_log10() +
          scale_y_log10()

       print(g3)
    Scale transformations happen before the statistics,
    so the models are fitted on log10 values.

                                                         26 of 41
Building a plot layer by layer: facets

       g4 <- g3 +
       facet_wrap(~severity, ncol = 3)
       print(g4)

                                        27 of 41
Building a plot layer by layer: finishing touches

       g5 <- g4 +
          labs(
             x = "IL-6 (pg/mL)",
             y = "CRP (mg/L)",
             colour = "Inflammation severity") +
          theme_minimal() +
          theme(legend.position = "bottom")

                                                   28 of 41
The same plot in base graphics and ggplot2

base graphics                                  ggplot2

   pal <- c("green", "orange", "red",             ggplot(cohort,
                 "purple", "blue")                   aes(il6, crp, colour = severity)) +
                                                     geom_point(alpha = 0.3, size = 1) +
   plot(crp ~ il6, data = cohort,                    scale_x_log10() +
      log = "xy", pch = 16, cex = 0.6,               scale_y_log10() +
      col = adjustcolor(pal[cohort$severity],        labs(x = "IL-6 (pg/mL)",
                0.3),                                   y = "CRP (mg/L)",
      xlab = "IL-6 (pg/mL)",                            colour = "Severity")
      ylab = "CRP (mg/L)")

   legend("bottomright", pch = 16, cex = 0.7,
      col = pal, title = "Severity",
      legend = levels(cohort$severity))

                                                                                          29 of 41
Aesthetic mapping

p <- ggplot(cohort, aes(x = bmi, y = il6)) +  p <- ggplot(cohort, aes(x = bmi, y = il6)) +
        geom_point(aes(colour = sex))                 geom_point(aes(size = age), alpha = 0.3)

Note how alpha is set outside aes(): it is a parameter, not a variable.

                                                                         30 of 41
Be careful where you put parameters!
         p + geom_point(colour = "darkblue")

         # Probably not what you want!
         p + geom_point(aes(colour = "darkblue"))

Inside aes() the string becomes a (constant) variable: default palette plus a legend.              31 of 41

As a rule of thumb, if you want to set a parameter to a single value, do it outside aes(). If you
want to map a variable to an aesthetic, put it inside aes().
Geoms

       df <- data.frame(
          x = c(3, 1, 5),
          y = c(2, 4, 6),
          label = c("a", "b", "c"))

       p <- ggplot(df, aes(x, y, label = label)) +
          geom_xxx()

                                                    32 of 41
Combining geoms

           You can combine multiple geoms in a single plot
           Each geom can have its own mapping and parameters
           The order of the layers matters: later layers are drawn on top of earlier ones

ggplot(cohort,
   aes(x = severity, y = il6)) +

geom_boxplot(outlier.shape = NA) +
geom_jitter(width = 0.1,

                   alpha = 0.2,
                   size = 1) +
scale_y_log10() +
labs(x = "",
       y = "IL-6 (pg/mL)")

outlier.shape = NA removes the points outside the whiskers from the boxplot, so they don't  33 of 41
obscure the jittered points.
Distributions: histograms on a log scale

         library(cowplot) # for plot_grid()

         h1 <- ggplot(cohort, aes(x = crp)) +
            geom_histogram(bins = 50)

         h2 <- h1 + scale_x_log10()

         plot_grid(h1, h2, nrow = 1)

                                               34 of 41
Stats: counts or density

       ggplot(cohort, aes(x = crp)) +
          geom_histogram(
             aes(y = after_stat(density)),
             bins = 50, fill = "grey70") +
          geom_density(colour = "red") +
          scale_x_log10()

    after_stat(density) rescales the bars so the
    histogram and the density curve share an axis.

                                                    35 of 41
Position adjustment

         p <- ggplot(cohort, aes(severity, fill = sex)) +
            guides(x = guide_axis(angle = 45))

         p1 <- p + geom_bar(position = "stack") + ggtitle("stack")
         p2 <- p + geom_bar(position = "dodge") + ggtitle("dodge")
         p3 <- p + geom_bar(position = "fill") + ggtitle("fill")

         plot_grid(p1, p2, p3, nrow = 1)

                                                                    36 of 41
Choosing colours

           About 1 in 12 men has some form of colour vision deficiency: avoid red versus green
           Ordered groups (severity, dose): sequential palette, e.g. viridis
           Unordered groups (sex, treatment): qualitative palette, e.g. Okabe-Ito
           Avoid rainbow(): no natural order, uneven brightness
           Check your figure in greyscale
      Palette viewer (color-blind simulation available): https://paletton.com/

                                                                                                                                                                                                                    37 of 41
Colour palettes in R

> colors() # Shows all the in-built named colors in R

[1] "white"           "aliceblue"               "antiquewhite"

[4] "antiquewhite1"   "antiquewhite2"           "antiquewhite3"

[...]

[652] "yellow"        "yellow1"                        "yellow2"

[655] "yellow3"       "yellow4"                        "yellowgreen"

# Create a custom palette of 5 colours from red to purple
# Colors are represented in hexadecimal RGB format (red, green, blue)
# each component is represented by two hexadecimal digits (00 to FF)
> colorRampPalette(c("red", "purple"))(5)

   [1] "#FF0000" "#E7083C" "#CF1078" "#B718B3" "#A020F0"

> rainbow(7)
   [1] "#FF0000" "#FFDB00" "#49FF00" "#00FF92" "#0092FF" "#4900FF" "#FF00DB"

> library(RColorBrewer)
> brewer.pal(3, "BuGn")

   [1] "#EDF8FB" "#B2E2E2" "#66C2A4" "#238B45"

                                                                              38 of 41
Saving your graph to a file

      Base graphics: open a device, plot, close the device
         # Also, jpeg(), tiff(), pdf(), svg() etc.
         png("crp_il6.png",
                width = 6, height = 4.5,
                units = "in", res = 300)
         plot(crp ~ il6, data = cohort, log = "xy")
         dev.off()

      ggplot2
         ggsave("crp_il6.png", plot = g8,
                    width = 6, height = 4.5, dpi = 300)

      Vector formats (PDF, SVG) for line art; PNG or TIFF for dense scatter plots. Check the journal's size
      and dpi requirements.

                                                                                                                                                                                                                    39 of 41
Base graphics or ggplot2?

base graphics                            ggplot2
    quick exploration                       consistent grammar
    no extra packages                       groups, legends, facets automatic
    full manual control                     easy to restyle
    groups, legends and panels by hand      needs tidy data

Pick one system per figure, and keep a consistent look within a paper/report/thesis.

                                                                                      40 of 41
Exercise

      Using inflammation_cohort.csv:
         1. Plot tnf against il6 in base R. Do you need log axes?
         2. Recreate it in ggplot2, coloured by sex
         3. Compare tnf across severity using only 8 patients per group. Show the points
         4. Export your best figure as a 300 dpi PNG, 6  4 inches
         5. Now try redrawing a misleading chart you have found (paper, news) honestly!

                                                                                                                                                                                                                    41 of 41



---

# FILE: W09_R_Markdown.md

# Week 9 — R Markdown


---

来源提取文件：`ADS2_Lec_1.9_R_Markdown_WanluLiu.txt`

APPLIED DATA SCIENCE 2

R Markdown

Sharing analysis through
reproducible reports

Wanlu Liu

wanluliu@intl.zju.edu.cn
Applied Data Science 2  Week 9  9 November 2026
Why What How So what

Original lecture materials: Dmytro Shytikov        01
R MARKDOWN                                  02

Today's questions                           What

01                                          What should we share, and how can markup
                                            help?
Why

Why share data and analysis code?

03                                          04

How                                         So what

How does the R Markdown workflow produce a  What do updates and important features enable?
report?

Today's goal: recognise, generate and update a small R Markdown report.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                  02
WHY

A result needs an explanation

How can someone else understand, rerun and
update your analysis?

 Can a colleague understand your figure?
 Can they see how you produced it?
 Can they update it when new data arrive?

Wanlu Liu  wanluliu@intl.zju.edu.cn        03
WHY

Why share research data?

 Combine measurements across a team               The recipient needs the
 Get help with an analysis                        evidence and enough context to
 Allow others to examine and reuse the            use it.

   evidence                                        Think about a collaborator who was absent when the
 Provide data for collaborators, clients, or the  measurements were collected.

   public

Wanlu Liu  wanluliu@intl.zju.edu.cn               04
WHY

Why share analysis code?

 Show the steps between data and results       Code records the steps
                                                between the data and the result.
 Help collaborators repeat or extend the
   analysis                                     Your future self is also a collaborator.

 Preserve continuity for your future self and
   your team

 Allow others to inspect and discuss your
   methods

Wanlu Liu  wanluliu@intl.zju.edu.cn            05
WHAT

What would you send?

A collaborator asks to check your
cell adhesion analysis.

What files and explanations would you send?

Take 20 seconds to think, then suggest one item.

Wanlu Liu  wanluliu@intl.zju.edu.cn              Cell adhesion example from the original lecture

                                                                                                                                                                                    06
WHAT

Raw data and tidy data

Raw describes the recording stage                             An analysis table still needs variable definitions and processing instructions.
Preserve the measurements as originally
recorded.                                                                                                                                                                                       07
Tidy describes the table structure
Each column is a variable. Each row is an
observation.

Raw and tidy describe different properties; original records
can already be tidy.

Wanlu Liu  wanluliu@intl.zju.edu.cn
WHAT

Documentation gives data meaning

 Variable names and units

 Experimental design and observation
   identifiers

 Choices made when summarising
   measurements

 Enough context for someone else to interpret
   the values

Wanlu Liu  wanluliu@intl.zju.edu.cn            Documentation should explain how to interpret the measurements.

                                                                                                                                                                                  08
WHAT

Processing instructions connect the pieces

01                                         02

Raw measurements                           Processing and tidying steps

Preserve the original records.             Record the operations and the reasons for them.

03                                         04

Analysis-ready data                        Analysis and reported results

Define variables, units and observations.  Keep the calculations linked to the findings.

Precise processing instructions, ideally code, connect each stage.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                        09
WHAT

But how to share?

How can we combine a readable          Readers need a clear explanation of the
report with executable analysis?         findings.

                                       Collaborators need the data and executable
                                         steps.

                                       The report should stay consistent when the
                                         analysis changes.

Wanlu Liu  wanluliu@intl.zju.edu.cn  10
WHAT

Possible options

Option  Useful for                                      What still needs attention

Data and scripts Inspecting and repeating the analysis  Explaining the result as a coherent report
                                                        Keeping manually inserted results up to date
Word    Familiar editing and report writing             Providing source files for rerunning
                                                        Connecting the output to its analysis source
PDF     A stable reading copy

HTML    Browser access and linked content

R Markdown can generate the reading copy from a source containing text and analysis code.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                  11
WHAT

Content and style

 Write the content and document structure in a
   source file.

 Use a template or output settings to control
   presentation.

 Generate the final document in the required
   format.

The source describes content and structure. Output settings
control much of the final appearance.

                                                             Content and style: the distinction used in the original lecture.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                                           12
WHAT

Markup languages

 Markup adds information about structure to        A heading written as markup
   plain text.
                                                       <h1>Stopping distance</h1>
 A heading, emphasis or link uses a
   recognisable notation.                           The renderer recognises the heading tags.

 A renderer interprets that notation for display.  The displayed heading

 HTML and Markdown use different markup            Stopping distance
   conventions.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                           13
WHAT

The same text in HTML and Markdown

HTML                                                     Markdown

   <h2>Stopping distance</h2>                               ## Stopping distance
   <p>We examine                                            We examine **speed**.
   <strong>speed</strong>.</p>                              - Inspect the data
   <ul>                                                     - Draw a figure

       <li>Inspect the data</li>                         Simple punctuation describes the same structure.
       <li>Draw a figure</li>
   </ul>

Tags identify headings, paragraphs, emphasis and lists.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                       14
WHAT

Markdown adds structure to plain text

# Stopping distance                            Headings organise the report
                                               Simple marks indicate emphasis and
We examine **speed** and stopping distance.
                                                 links
- Inspect the data                             The source remains readable as text
- Draw a figure
- Explain the result

[R Markdown](https://rmarkdown.rstudio.com/)

Wanlu Liu  wanluliu@intl.zju.edu.cn          15
WHAT

Markdown in a nutshell

 A plain-text source with simple document       Conversion tools and output dependencies connect a Markdown source to
   structure.                                    these formats.

 Readable while writing and straightforward to                                                                                                                                16
   share.

 Conversion tools can produce different output
   formats.

 R Markdown adds executable chunks and
   generated results.

Wanlu Liu  wanluliu@intl.zju.edu.cn
WHAT

Markdown and R Markdown

Markdown                                       R Markdown
Plain text with marks for headings, emphasis,  A document workflow that can execute code
lists and links.                               and insert its results.

   # A heading                                    ```{r data-summary}
                                                  summary(analysis_data)
   Some **important** text.                       ```
A displayed code listing is still text.
                                               Outputs can include HTML, Word and PDF.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                      17
WHAT

A report and its supporting files

Material                              What it gives the recipient

Rendered report                       A readable explanation of the findings

Data and documentation The evidence and its meaning

Analysis code                         The operations used to obtain the results

R Markdown source                     Explanations and executable code in one document

When data change, manually copied figures and typed results can become inconsistent.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                    18
HOW

The report we will create

 A question and explanation                             Stopping distance report
 A summary and figure generated by R
 Calculated values inside sentences                     Speed  10 mph
 One source document that can be
                                                         44 observations
   regenerated                                           Mean stopping distance: 47.39 feet

Data: R's built-in cars dataset. Speed in mph, stopping
distance in feet.

Download the complete .Rmd example

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                         19
HOW

R Markdown's workflow

knitr executes the code. Pandoc converts the document.
A LaTeX-based PDF route also needs a TeX installation.

Wanlu Liu  wanluliu@intl.zju.edu.cn                    20
HOW

Create an R Markdown file

 In RStudio: File, New File, R Markdown
 Enter a title and choose HTML output
 Save the file in your project folder
 Keep related source files and data organised

   together

You need R, the rmarkdown package and a rendering setup.
RStudio bundles Pandoc.

                                                          File > New File > R Markdown  choose HTML for the first report.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                                        21
HOW

Three parts of an .Rmd file

---                                          1. YAML header
title: "Stopping distance report"
output: html_document                        Title and output settings.
---
                                             2. Markdown text
## Question
How does stopping distance vary with speed?  Question, method and interpretation.

```{r data-filter}                           3. R code chunks
min_speed <- 10
analysis_data <- subset(cars, speed >=       Prepare data and perform calculations.
min_speed)
```

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                 22
HOW                                    The header starts and ends with ---
                                       Title and author describe the
The YAML header
                                         document
   ---                                 output selects the rendered format
   title: "Stopping distance report"   Keep the first report's settings simple
   author: "Wanlu Liu"
   output: html_document                                                                                                                          23
   ---

Wanlu Liu  wanluliu@intl.zju.edu.cn
HOW

Write the explanation as Markdown

## Question                                    State what the data contain
                                               Explain what each analysis step does
How does stopping distance vary with speed?    Use headings to guide the reader
                                               Keep interpretation beside the
The cars data record speed in **mph**
and stopping distance in **feet**.               relevant output

## Interpretation

Within these observations, stopping distance
generally increases with speed.

Wanlu Liu  wanluliu@intl.zju.edu.cn          24
HOW

Displayed code and executable code

Displayed code                                  Executable code chunk

   ```r                                            ```{r data-summary}
   summary(analysis_data)                          summary(analysis_data)
   ```                                             ```

Shows a code listing. This block does not run.  Runs during Knit and can insert its output.

The braces around r identify an executable R chunk.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                         25
HOW

Generate a summary and a figure

```{r data-summary}                           Use the analysis_data object created
summary(analysis_data)                          earlier
```
                                              Knit inserts the summary as text
```{r stopping-distance-plot}                   output
plot(dist ~ speed, data = analysis_data,
                                              R generates the scatterplot
         xlab = "Speed (mph)",
         ylab = "Stopping distance (feet)",   Label the axes with variables and
         pch = 19)                              units
```

Wanlu Liu  wanluliu@intl.zju.edu.cn         26
HOW

Put calculated values into sentences

   The selected data contain
   `r nrow(analysis_data)` observations.

   The mean stopping distance is
   `r round(mean(analysis_data$dist), 2)` feet.

   Rendered sentence
   The selected data contain 44 observations.
   The mean stopping distance is 47.39 feet.

Wanlu Liu  wanluliu@intl.zju.edu.cn             27
HOW

Three useful chunk options

Chunk setting                         Run the code?  Show code?                             Show output?

echo=FALSE                            Yes            No                                     Yes

eval=FALSE                            No             Yes                                    No new output

include=FALSE                         Yes            No                                     No

Each row changes one option and assumes the other display settings stay at their defaults.

Check your understanding: does echo=FALSE stop the code running?

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                       28
HOW

Knit the report

 Save the source document
 Click Knit
 Watch the code chunks execute
 Open the generated report and inspect the

   result

Knit normally starts a fresh R session. Put data
preparation and required package loading inside the
document.

                                                     Run the whole document, then inspect the generated report.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                             29
SO WHAT

Change the data, regenerate the report

   min_speed <- 10 # change to 15
   analysis_data <- subset(cars, speed >= min_speed)

Speed  10 mph                         Speed  15 mph

44 observations                       27 observations
Mean stopping distance: 47.39 feet    Mean stopping distance: 56.81 feet

Wanlu Liu  wanluliu@intl.zju.edu.cn                                      30
SO WHAT

Important features

01                                                     02

Control report output                                  Choose an editing view

Control the report: figure files, dimensions and code  Choose an editing view: source or visual mode.
visibility.

03                                                     04

Use other code engines                                 Extend document publishing

Extend computation: code engines beyond R.             Extend publishing: Pandoc, citations,
                                                       cross-references and LaTeX.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                   31
SO WHAT

Exporting figures

Standard R code                                                   R Markdown chunk options

   png("images/cars.png", units="in",                                ```{r cars-figure, fig.width=5,
           width=5, height=4, res=300)                               fig.height=4, dpi=300}
                                                                     plot(dist ~ speed, data=analysis_data,
   plot(dist ~ speed, data=analysis_data,
             xlab="Speed (mph)",                                               xlab="Speed (mph)",
             ylab="Stopping distance (feet)")                                  ylab="Stopping distance (feet)")
                                                                     ```
   dev.off()

Open a graphics device, draw the plot, then close it. The folder  Add fig.path="images/" and fig.ext="png" to control
must exist.                                                       exported files; fig.cap supplies a caption.

                                                                  Figure width and height use inches.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                                   32
SO WHAT

Source and visual editing

Source mode shows Markdown and chunk syntax.  Visual mode provides a formatted editing interface.

Both edit the source. Check the knitted output whichever mode you use.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                               33
SO WHAT                                       Examples

Not just R                                    R  Python  SQL
                                              Bash  Julia
Inspect the registered engines
                                              Other engines need the relevant software
   sort(names(knitr::knit_engines$get()))     and configuration.
The list depends on your knitr installation.
                                                                                                                                                           34
Wanlu Liu  wanluliu@intl.zju.edu.cn
SO WHAT

RStudio's hidden tools

EXECUTE                               CONVERT                         PDF ROUTE

knitr                                 Pandoc                          LaTeX

Runs the chunks and gathers           Converts the document into the  A LaTeX-based PDF output
their output with the text.           requested format.               needs an installed TeX
                                                                      distribution.

RStudio bundles Pandoc. A LaTeX installation is a separate requirement.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                            35
SO WHAT

Pandoc

pandoc --version                               Converts between many document
                                                 formats
# Example: convert an existing Markdown file
pandoc report.md -o report.docx                Uses templates and options to control
                                                 output

                                               Supports filters for additional document
                                                 processing

                                               Works on the document after the analysis
                                                 has run

Wanlu Liu  wanluliu@intl.zju.edu.cn          36
SO WHAT

Cross-referencing in R Markdown

---                                               Bibliography citations
output:
                                                  Citation keys identify records in a bibliography file.
   html_document:
       pandoc_args: ["--filter=pandoc-crossref"]  Figure references

bibliography: "references.bib"                    This example needs pandoc-crossref installed
---                                               and available on the system path.

A citation appears here [@reference_key].         The figure and bibliography files must also exist.
                                                  Other supported workflows include bookdown.
See [Figure @fig:cars].
![Stopping distance](images/cars.png){#fig:cars}

Wanlu Liu  wanluliu@intl.zju.edu.cn              37
SO WHAT

R Markdown and LaTeX

 LaTeX is a document preparation system             Mathematical notation

 It supports structured documents and mathematical     $y = \alpha + \beta x$
   notation
                                                     y =  + x
 R Markdown can use a LaTeX-based route to PDF
                                                     A LaTeX-based PDF output requires a LaTeX installation.
 Advanced layout requires additional syntax and     TinyTeX is one recommended option.
   configuration

Wanlu Liu  wanluliu@intl.zju.edu.cn                 38
SO WHAT

Sharing a report that others can use

Send for reading                       Send for rerunning

The rendered HTML, PDF or Word report  The .Rmd source

Definitions, units and interpretation  Required data and supporting files

A clear account of analysis choices    Package requirements and instructions

A reusable analysis needs the source, data and enough context to run it.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                          39
SO WHAT

What can you now explain?

01 Why share data and analysis code?
02 What information belongs with the results?
03 What are the three parts of an .Rmd file?
04 What happens when you click Knit?
05 How do you keep the report consistent after a change?

Wanlu Liu  wanluliu@intl.zju.edu.cn                      40
SO WHAT

               Thank you for your attention!

Wanlu Liu  wanluliu@intl.zju.edu.cn          41
OPTIONAL EXTENSION

An extended YAML header

---                                                  A header can specify templates and
title: "R Markdown"                                    presentation settings
output:
                                                     Bibliography and citation styles can be
   powerpoint_presentation:                            configured here
       reference_doc: "templates/my-template.pptx"
       slide_level: 2                                Use project-relative paths for files that
                                                       travel with the project
bibliography: "references.bib"
csl: "styles/elsevier-harvard.csl"
---

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                             A1
OPTIONAL EXTENSION

Further reading and optional extensions

Optional topics                                 Reading and documentation

 R Notebooks and interactive report workflows   R Markdown: The Definitive Guide
 bookdown and cross-referencing                 R Markdown lessons
 Advanced Pandoc options and filters            bookdown
 LaTeX-based publishing                         Pandoc manual
 Quarto                                         Quarto documentation
                                                 The Leek group guide to data sharing

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                    A2



---

# FILE: W10_Comparing_Two_Means_Simulation.md

# Week 10 — Comparing Two Means Using Simulation


---

来源提取文件：`ADS2_Lec_1.10_Comparing_two_means_using_simulation.txt`

  ADS2 Lecture 1.10
Comparing two means

    using simulation

                         Dr Duncan MacGregor
                     duncan.macgregor@ed.ac.uk

                          Semester 1, Week 10
                                   2026-27
Outline

            Comparing two means vs. two
            distributions
             Statistical inference
             Effect size vs. statistically significant

                difference
             Central limit theorem

            When and why do we use simulations?

            How do we use simulations?
What do you think about this?
Imagine you want to compare two quantities

    Happiness ratings of UoE students based in Edinburgh and in Haining

    Satisfaction ratings of coffee on ZJU international campus in 2024/25
    and 2025/26 (assume the same people provide ratings)

    Average activity of prefrontal cortex (PFC) neurons with a baseline (4 Hz)
Imagine you want to compare two quantities

    Happiness ratings of UoE students based in Edinburgh and in Haining
          2 independent samples

    Satisfaction ratings of coffee on ZJU international campus in 2024/25
    and 2025/26 (assume the same people provide ratings)

    Average activity of prefrontal cortex (PFC) neurons with a baseline (4 Hz)
Imagine you want to compare two quantities

    Happiness ratings of UoE students based in Edinburgh and in Haining
          2 independent samples

    Satisfaction ratings of coffee on ZJU international campus in 2024/25
    and 2025/26 (assume the same people provide ratings)

          2 paired samples => take the difference, treat as 1 sample

    Average activity of prefrontal cortex (PFC) neurons with a baseline (4 Hz)
Imagine you want to compare two quantities

    Happiness ratings of UoE students based in Edinburgh and in Haining
          2 independent samples

    Satisfaction ratings of coffee on ZJU international campus in 2024/25
    and 2025/26 (assume the same people provide ratings)

          2 paired samples => take the difference, treat as 1 sample

    Average activity of prefrontal cortex (PFC) neurons with a baseline (4 Hz)
          1 sample, compare with a number
What do we actually compare?

         Two means
         or
         A mean with a value (<=> meanvalue with 0)
What do we actually compare?

         Two means
         or
         A mean with a value (<=> meanvalue with 0)

         What exactly does it mean?
What do we actually compare?

         Two means
         or
         A mean with a value (<=> meanvalue with 0)

         What exactly does it mean?
         One mean is greater than the other (or a value)
What do we actually compare?

         Two means
         or
         A mean with a value (<=> meanvalue with 0)

         What exactly does it mean?
         One mean is greater than the other (or a value)
         Well that's just yes or no...
What do we actually compare?

         Two means
         A mean with a value (<=> meanvalue with 0)

         What exactly does it mean?
         One mean is greater than the other (or a value)
         Well that's just yes or no...

         But what are we interested in statistically speaking?
What are we interested in statistically speaking?

    (most of the time) Future prediction!
What are we interested in statistically speaking?

    (most of the time) Future prediction!
    If we get one student in Edinburgh and another in Haining, what's the
    probability that the former will be more happy than the latter?
What are we interested in statistically speaking?

    (most of the time) Future prediction!
    If we get one student in Edinburgh and another in Haining, what's the
    probability that the former will be more happy than the latter?
    If we take a random member of ZJU international campus, what's the
    probability that s/he was more happy with coffee in 2024/25 than in 2025/26?
What are we interested in statistically speaking?

    (most of the time) Future prediction!
    If we get one student in Edinburgh and another in Haining, what's the
    probability that the former will be more happy than the latter?
    If we take a random member of ZJU international campus, what's the
    probability that s/he was more happy with coffee in 2024/25 than in 2025/26?
    If we take a random PFC neuron in our experiment, what's the probability that
    its activity is above 4 Hz?
What are we interested in statistically speaking?

    (most of the time) Future prediction!
    If we get one student in Edinburgh and another in Haining, what's the
    probability that the former will be more happy than the latter?
    If we take a random member of ZJU international campus, what's the
    probability that s/he was more happy with coffee in 2024/25 than in 2025/26?
    If we take a random PFC neuron in our experiment, what's the probability that
    its activity is above 4 Hz?

    Effect size! How to estimate this?
Distributions!

                Sampling

                Comparing area under
                curve to the right/left
                of a value, e.g. can I
                pass through the right
                side without getting
                significantly wet
How can we know this?

                       Sampling

                       Comparing area under
                       curve to the right/left
                       of a value, e.g. can I
                       pass through the right
                       side without getting
                       significantly wet

                       e.g. getting less
                       than 1% of water
How can we know this?

   Ideally, know the underlying
   distribution, e.g. normal
How can we know this?

   Ideally, know the underlying
   distribution, e.g. normal

   compute its Cumulative Distribution
   Function value based on known
   parameter(s)
How can we know this?

   Ideally, know the underlying
   distribution, e.g. normal

   compute its Cumulative Distribution
   Function value based on known
   parameter(s)

   e.g. cdfnormal(1.96) = 0.975
   in R, pnorm(1.96)
How can we know this?

   Ideally, know the underlying
   distribution, e.g. normal

   compute its Cumulative Distribution
   Function value based on known
   parameter(s)

   e.g. cdfnormal(1.96) = 0.975
   in R, pnorm(1.96)
   or its inverse, if cdf value is known
   in R, qnorm(0.975)
Gamma distribution

     for the water
   pipe example...

     https://stats.stackexchange.com/questions/190465/how-to-draw-fitted-graph-and-
     actual-graph-of-gamma-distribution-in-one-plot
Something happened here... 

                                                                                   Sampling
                                                                                   Comparing a known
                                                                                   distribution with a sample
Something happened here... 

                                                                                   Sampling
                                                                                   Comparing a known
                                                                                   distribution with a sample
                                                                                   How likely is it that their
                                                                                   means are the same?
Comparing the means

      What will it depend on:
Comparing the means

      What will it depend on:
      - Effect size (distribution-based)
      e.g. r2, Cohen's d = (1  2)/
Comparing the means

      What will it depend on:
      - Effect size (distribution-based)
      e.g. r2, Cohen's d = (1  2)/
      - Sample size n
      s.e.m. =  / sqrt(n)
Comparing the means

      What will it depend on:
      - Effect size (distribution-based)
      e.g. r2, Cohen's d = (1  2)/
      - Sample size n
      s.e.m. =  / sqrt(n)

      Hence, we can have a fairly large effect size but no significant
      difference between the means or a very small effect size but a
      significant difference between the means
Remember the Central Limit Theorem!

   after all, we want to compare means...

                                                                                                                                               https://www.youtube.com/watch?v=YAlJCEDH2u
                                                                                                                                               Y
Why simulations?

      Try to understand how distributions work
Why simulations?

      Try to understand how distributions work
      What if we just want to compare 2 means?
      Two sample Student's T test (next week)
Why simulations?

      Try to understand how distributions work
      What if we just want to compare 2 means?
      Two sample Student's T test (next week)
      What if our data doesn't satisfy the assumptions
      E.g. our distributions are not normal but known, e.g. uniform or exponential
      our sample size is small
Why simulations?

      Try to understand how distributions work
      What if we just want to compare 2 means?
      Two sample Student's T test (next week)
      What if our data doesn't satisfy the assumptions
      E.g. our distributions are not normal but known, e.g. uniform or exponential
      our sample size is small

      Convert data to ranks, use a rank-based test, e.g. Wilcoxon rank sum
      In doing so, we lose their underlying distributions...
Why simulations?

   If distributions can be mathematically expressed, there could be a
   mathematical solution for the comparison between two means (or a mean
   and a value)
Why simulations?

   If distributions can be mathematically expressed, there could be a
   mathematical solution for the comparison between two means (or a mean
   and a value)
   But, do we want to try to find it?
Why simulations?

   If distributions can be mathematically expressed, there could be a
   mathematical solution for the comparison between two means (or a mean
   and a value)

   But, do we want to try to find it?

   Sometimes, our distributions may not be mathematically expressed but could
   be easy to sample

   Sometimes the two samples we compare may have very different properties

   Sometimes our random variables may not be independent and identically
   distributed, but may follow some peculiar rule, as in the example later
Why simulations?

   If distributions can be mathematically expressed, there could be a
   mathematical solution for the comparison between two means (or a mean
   and a value)
   But, do we want to try to find it?
   Sometimes, our distributions may not be mathematically expressed but could
   be easy to sample
   Sometimes the two samples we compare may have very different properties
   Sometimes our random variables may not be independent and identically
   distributed, but may follow some peculiar rule, as in the example later

   In all these cases, performing standard statistical tests may not be a good idea
   Instead, we can use simulations to estimate our predictions (p values)!
So we want to use a simulation, what next?

     Need to have one or two samples
     Know what kind of distribution they follow
     Estimate its parameters for each sample (e.g. ,  for normal,  for
     exponential)
So we want to use a simulation, what next?

     Need to have one or two samples
     Know what kind of distribution they follow
     Estimate its parameters for each sample (e.g. ,  for normal,  for
     exponential)
     Be able to generate equivalent random samples of the same size!
     e.g. rnorm(N, mean(our_sample), sd(our_sample))
So we want to use a simulation, what next?

     Need to have one or two samples
     Know what kind of distribution they follow
     Estimate its parameters for each sample (e.g. ,  for normal,  for
     exponential)
     Be able to generate equivalent random samples of the same size!
     e.g. rnorm(N, mean(our_sample), sd(our_sample))

     Sometimes we may instead have an empirical distribution and use it for
     sampling
     e.g. sample(empirical_distribution, N)
The simulation procedure

     1. Need to have a random variable to sample from (either a parametric
     distribution or an empirical one)
The simulation procedure

     1. Need to have a random variable to sample from (either a parametric
     distribution or an empirical one)
     2. Sample it many times (the more the merrier)
The simulation procedure

     1. Need to have a random variable to sample from (either a parametric
     distribution or an empirical one)

     2. Sample it many times (the more the merrier)

     3. Count how many times something we're interested in happens
     e.g. random variable is above/below certain value, if we're interested in effect
     size
     e.g. mean of our generated sample is above/below the mean of our other
     generated sample or a certain value, if we're interested in significant difference
     between two means or between a mean and a value
How many times?

    It can take up memory and/or computing
    time (often you can exchange them!)
    In the worst case, crash your computer or
    take ages to complete...
How many times?

    It can take up memory and/or computing
    time (often you can exchange them!)

    In the worst case, crash your computer or
    take ages to complete...

    Errors can be estimated!

    e.g. let's look at mean values of
    abs(mean(rnorm(repetitions,0,1)<1.96) 
    pnorm(1.96))
How many times?

    It can take up memory and/or computing
    time (often you can exchange them!)

    In the worst case, crash your computer or
    take ages to complete...

    Errors can be estimated!

    e.g. let's look at mean values of
    abs(mean(rnorm(repetitions,0,1)<1.96) 
    pnorm(1.96))

    For more complicated simulations not
    exactly the same but similar trend
How many times?

    It can take up memory and/or computing
    time (often you can exchange them!)

    In the worst case, crash your computer or
    take ages to complete...

    Errors can be estimated!

    e.g. let's look at mean values of
    abs(mean(rnorm(repetitions,0,1)<1.96) 
    pnorm(1.96))

    For more complicated simulations not
    exactly the same but similar trend
How many times? Inherent limitations

    Usually 10000-100000 is enough, but can depend on task demands
    When is it definitely not good enough?
How many times? Inherent limitations

    Usually 10000-100000 is enough, but can depend on task demands
    When is it definitely not good enough?
    Very small P-values!
    What can be done?
How many times?

    Usually 10000-100000 is enough, but can depend on task demands
    When is it definitely not good enough?
    Very small P-values!
    What can be done?
    No simple solution, but some shortcuts possible, e.g.

      Sample only a part of the distribution where the event of interest can occur
      Need to know which exactly part, also be sure!
An example where simulation can help...?

   AVOIDING LES ENTARTEURS

   Billy Goats, Chairman and CEO of industry giant Mycowsoft, is
   visiting his European branch offices. But alas, the notorious Le
   Gloupier is at it still, and has placed his agents (the entarteurs) in
   the streets of Europe, waiting to throw cream pies in celebrities'
   faces. Luckily, Mycowsoft Corporate Intelligence has determined
   how many entarteurs lie in wait along each of the routes between
   offices, and has asked you to plan Billy's visits so as to minimize
   the number of pies Billy has to wipe off his face.

   Billy needs to visit all N of Mycowsoft's corporate offices, each one
   exactly once, starting from any of them and ending in any other.
   You should create such a route and print the office numbers
   visited in order. Your solution will be scored based on how many
   entarteurs were encountered; the better (smaller) that number is,
   the more points you get for that test case.
An example where simulation can help...?

                         How would you solve this?

AVOIDING LES ENTARTEURS

Billy Goats, Chairman and CEO of industry giant Mycowsoft, is           Starring...
visiting his European branch offices. But alas, the notorious Le
Gloupier is at it still, and has placed his agents (the entarteurs) in
the streets of Europe, waiting to throw cream pies in celebrities'
faces. Luckily, Mycowsoft Corporate Intelligence has determined
how many entarteurs lie in wait along each of the routes between
offices, and has asked you to plan Billy's visits so as to minimize
the number of pies Billy has to wipe off his face.

Billy needs to visit all N of Mycowsoft's corporate offices, each one   More in the
exactly once, starting from any of them and ending in any other.        practical &
You should create such a route and print the office numbers             problem set!
visited in order. Your solution will be scored based on how many
entarteurs were encountered; the better (smaller) that number is,
the more points you get for that test case.



---

# FILE: W11_t-test_How_It_Works.md

# Week 11 — The t-test: How It Works


---

来源提取文件：`ADS2_Lec_1.11_The_t-test_how_it_works.txt`

     ADS2 Lecture 1.11

The mathematics of the t-test -
 Why and when does it work?

                                Dr Duncan MacGregor
                            duncan.macgregor@ed.ac.uk

                                 Semester 1, Week 11
                                          2026-27
This statistics lecture contains trade secrets!

                             William Sealy Gosset, Head Experimental Brewer at
                               Guinness

                             Developed statistical techniques to assess quality of
                               the finished product based on sampling during
                               production.

                             He published his 1908 paper under the pseudonym
                               `Student' which is where the Student in Student's t-
                               distribution comes from.
Student's original paper (actually, Gosset's!)
Rationale for the t-test

        What do we mean when we say two values are `different'?
        Is the difference in values greater than what we might expect?
Rationale for the t-test

        What do we mean when we say two values are `different'?
        Is the difference in values greater than what we might expect?
        Compare the sample mean to a known value or distribution.

              Null hypothesis: the values are equal, they come from the same
                population

        Appropriate for small sample sizes (n < 100)
        Generally, we assume a normal distribution of the underlying population
Learning Objectives

      After this lecture you should be able to . . .

        Understand the mathematics behind the t-test
        Use the Student's t-distribution to determine the significance of a

           given sample.
        Describe the assumptions that need to be met to apply the t-test

           appropriately.
Student's t-distribution

                                                              Continuous probability distribution
                                                              Symmetric and bell-shaped
                                                              Derived from a small sample size

                                                                where the population standard
                                                                deviation is unknown
How to calculate the t-statistic

     Difference

  =    in values
     Uncertainty

     in values
How to calculate the t-statistic

difference from the ref. value

sample mean                       assumed
                                  population mean
            - 
       =  

                                  sample size
standard deviation of the

           sample

  standard error of the mean
Student's t-distribution: approaching the normal distribution

                                                                                    The t-distribution is a
                                                                                   generalization of the
                                                                                   normal distribution.
                                                                                    Symmetric and
                                                                                   bell-shaped
Student's t-distribution: approaching the normal distribution

                                                                                    The t-distribution is a
                                                                                   generalization of the
                                                                                   normal distribution.

                                                                                    Symmetric and
                                                                                   bell-shaped

                                                                                    Depends on a single
                                                                                   parameter, the degrees
                                                                                   of freedom (d.o.f, see
                                                                                   next slide)

                                                                                    Heavier tailed
                                                                                       compared

                                                                                   to the normal at small
                                                                                   d.o.f.

                                                                                    As d.o.f. increase, it
                                                                                   converges to the normal
                                                                                   distribution
The t-distribution  full maths!

 ;      =     +  1       2 -+21                   = 1 -22
              2     1 +                                    2
                 
                 2                      standard normal distribution

where:

 t is the value of the statistic

  is the number of degrees of freedom

  is the gamma function, generalising the factorial

                                    

                      = -1 - 

                                   0
Degrees of freedom

            "The degrees of freedom in a statistical calculation represent how
             many values involved in a calculation have the freedom to vary."

                       Usually (always, in my experience!), this means...
                                                    - 1

                                             where n is the sample size
...or to put it another way
Critical values of the Student's t-distribution

                                                                                    Each t-value has an
                                                                                      associated probability,
                                                                                      determined by the
                                                                                      degrees of freedom.

                                                                                    Critical values can be
                                                                                      looked up in Statistical
                                                                                      Tables like this.

                                                                                    ...but nowadays you just
                                                                                      use a computer
Is the factory filling each bottle with enough Guinness?

measured mean  target mean   Millions of bottles are brewed every day, so
(495ml)        (500ml)         we can't check them all!

                             The volume of 20 bottles has been
                               measured.

                             The mean volume is 494.8 ml, but the
                               required volume is 500 ml.
Calculating the t-statistic

     -  494.8 - 500
 =                           =               = -1.48
      15.8 20

    measured mean               target mean
    (495ml)                     (500ml)
Does this t-statistic show a significant difference?

                                                                                         Observed t = -1.48
                                                                                         How many degrees
                                                                                         of freedom?
Does this t-statistic show a significant difference?

                                                                                         Observed t = -1.48
                                                                                         19 degrees of
                                                                                         freedom (n = 20)
Does this t-statistic show a significant difference?

                                                                                         Observed t = -1.48

                                                                                         19 degrees of
                                                                                         freedom (n = 20)

                                                                                         Assume a threshold
                                                                                         one-tailed p-value
                                                                                         0.05  critical t =
                                                                                         1.729

                                                                                         Is the factory filling
                                                                                         each bottle with
                                                                                         enough Guinness?
t-test in R

                     In R, use t.test(SAMPLE, mu = VALUE)

measured mean  target mean
(495ml)        (500ml)

 Much easier than looking up tables of critical values!
 Reports a p-value, here it is p = 0.15.
Assumptions required for using the t-statistic

     1. Data is continuous and randomly-selected

             (see lecture on sampling)

     2. The sample is normally distributed

             (see lecture on sampling distributions)

     3. The mean and standard error are independent

             (nearly always true, but could test by simulation)
FrequencyWhat if my sample is not normally distributed?

                      Mean Gene
                  Expression (FPKM)
          Gene expression measurements
          are frequently very far from the
          normal or t-distribution.
What if my sample is not normally distributed?

Frequency
                                                               Frequency

            Mean Gene                                                           log2(1 + Mean Gene
        Expression (FPKM)                                                        Expression (FPKM))

Gene expression measurements                                              Transformations, such as the
are frequently very far from the                                          logarithmic, can make your
normal or t-distribution.                                                 data more `normal'.
What if my transformed sample is still not normally
distributed???

                 Could try simulations or sampling from a known
                 distribution

                          see lecture on comparing two means using simulation
Learning Objectives

      Now you should be able to . . .

        Understand the mathematics behind the t-test
        Use the Student's t-distribution to determine the significance of a

           given sample.
        Describe the assumptions that need to be met to apply the t-test

           appropriately.
Next week...

        We are going to look at different variants of the t-test in more detail!



---

# FILE: W12_t-test_Variants.md

# Week 12 — The t-test: Applications and Variants


---

来源提取文件：`ADS2_Lec_1.12_The_t-test_applications_and_variants_pre.txt`

     ADS2 Lecture 1.12
   The t-test: practical
applications and variants

                         Dr Duncan MacGregor
                    duncan.macgregor@ed.ac.uk

                          Semester 1, Week 12
                                  2026-27
Learning Objectives

      After this lecture you should be able to . . .

        Describe variants of the t-test
              1-tailed vs 2-tailed
              1- vs 2-sample
              Paired vs unpaired

        Choose an appropriate type of t-test for a given problem
        Describe and use non-parametric alternatives to the t-test
Our earlier example

                        Is the factory filling each bottle with enough
                        Guinness?
Our earlier example

Is the factory filling each bottle with enough
Guinness?

measured mean        target mean
(495ml)              (500ml)
Our earlier example

Is the factory filling each bottle with enough
Guinness?

measured mean        target mean
(495ml)              (500ml)
one tailed vs two tailed t-test

   Compare the following two questions:
          Is the factory filling each bottle with too little Guinness?
          Is the factory filling each bottle with an incorrect volume (different from
             500ml)?
one tailed vs two tailed t-test

   Compare the following two questions:
          Is the factory filling each bottle with too little Guinness?
          Is the factory filling each bottle with an incorrect volume (different from
             500ml)?

1-tailed - Area of interest is only on one side  2-tailed - Area of interest is on both sides of
of                                               the
the distribution (e.g. 5%)                       distribution (e.g. 2.5% on each side)
Which one should I use?

                                                  One-tailed
                                                         If we look for outcomes in one direction
                                                            only, e.g. A > B (or A < B)
                                                         H0: A is not greater (or smaller) than B
                                                         H1: A is greater (or not smaller) than B

                                                  Two-tailed
                                                         If we look for outcomes in both
                                                           directions, e.g. A  B
                                                         H0: A is equal to B
                                                         H1: A is not equal to B
Critical values for 1-tailed and 2-tailed tests

 For the same significance level, the critical values for 1-tailed and 2-tailed tests are
 different!
1-sample vs 2-sample t-test

                                   Compare the following two
                                   questions

Is the factory filling each bottle with a volume  Is the factory in Dublin filling each bottle
different from 500ml?                             with a
                                                  volume different from the factory in
                                                  Glasgow?
1-sample vs 2-sample t-test

                                   Compare the following two
                                   questions

    Is the factory filling each bottle with a volume   Is the factory in Dublin filling each bottle
    different from 500ml?                              with a
                                                       volume different from the factory in
      difference from ref. value                       Glasgow?

                      - 
                 = / n

sample standard deviation
(estim, of the population  standard error of the mean
1-sample vs 2-sample t-test

                                   Compare the following two
                                   questions

    Is the factory filling each bottle with a volume   Is the factory in Dublin filling each bottle
    different from 500ml?                              with a
                                                       volume different from the factory in
      difference from ref. value                       Glasgow?

                      -                                diff. of means
                 = / n
                                                        = 1 - 2                    = 1 - 2
sample standard deviation                                     1      1
(estim, of the population  standard error of the mean         n1  +  n2           s12  +             s22
                                                                                  n1                 n2

                                                                  combined error

                                                       Equal variances            Unequal variances
                                                       Student's t-test               Welch's t-test
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2     1 = 7 2 =
             3.25
s12  +  s22
n1      n2   s1 = 2.58 s2 = 1.71
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2         1 = 7 2 =
                 3.25

s12  +  s22      s1 = 2.58 s2 = 1.71
n1      n2

              =  7 - 3.25         = 2.42

                 2.582  +  1.712
                   4         4
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2         1 = 7 2 =                     dof = (n1  1) + (n2  1) = 6
                 3.25                           = 0.05

s12  +  s22      s1 = 2.58 s2 = 1.71           t0.025, 6 = 2.45 > 2.42
n1      n2

                 7 - 3.25                      critical value  degrees of freedom

              =  2.582     1.712  = 2.42
                   4         4
                        +
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2         1 = 7 2 =                     dof = (n1  1) + (n2  1) = 6
                 3.25                           = 0.05

s12  +  s22      s1 = 2.58 s2 = 1.71           t0.025, 6 = 2.45 > 2.42
n1      n2

                 7 - 3.25                      critical value  degrees of freedom

              =  2.582     1.712  = 2.42
                   4         4
                        +

                                               We can't reject H0!
Paired vs unpaired t-test

    Paired t-test: Same subjects are measured at different times or under different conditions.
    Unpaired t-test: Different subjects are measured at different times or under different conditions.
Paired vs unpaired t-test

    Paired t-test: Same subjects are measured at different times or under different conditions.
    Unpaired t-test: Different subjects are measured at different times or under different conditions.
    Paired t-test example: You want to study the effect of a drug on the blood pressure of 10 patients.
    You measure the blood pressure of each patient before and after the administration of the drug.
Paired t-test  calculating t statistics

     The paired t-test is effectively a 1-sample t-test on the differences between the two
     measurements (with reference value = 0).

                                                                                      avg. difference between paired measurements

                                           
                                    = sd

                                            n

                                    standard deviation of the differences
t-test variants in R

    Use the t.test()function in R to perform a t-
    test.

       t.test(x, y = NULL,
       alternative = c("two.sided", "less", "greater"),
       mu = 0, paired = FALSE, var.equal = FALSE,
       conf.level = 0.95, ...)
t-test variants in R

    Use the t.test()function in R to perform a t-
    test.

       t.test(x, y = NULL,
       alternative = c("two.sided", "less", "greater"),
       mu = 0, paired = FALSE, var.equal = FALSE,
       conf.level = 0.95, ...)

                    1 sample                              2 sample
            mu = reference value   Must provide two vectors of values as x and

                     1-tailed                                      y
alternative = "greater" or "less"
                                        For Welch's t-test var.equal = FALSE

                                                           2-tailed
                                     alternative = "two.sided" (default)

      Paired                                  Unpaired
                                   paired = FALSE (default)
paired = TRUE
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
           2. What direction are you looking at? 1-tailed or 2-tailed?
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
           2. What direction are you looking at? 1-tailed or 2-tailed?
           3. Are you comparing 1-sample or 2-samples?
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
           2. What direction are you looking at? 1-tailed or 2-tailed?
           3. Are you comparing 1-sample or 2-samples?
           4. Are the observations paired or unpaired?
What to do when assumptions are not met?

    Normality of the sample(s)

           If the deviation from normality is small, the t-test is robust to it, and we can
             still use it.

           If the deviation from normality is large, we can try transforming the data
             and see if the data become more normal. Examples of transformations
             include log, square root, inverse, etc.

           If the data cannot be transformed, we can use a non-parametric test instead
             (see next slides - and be careful with this... you might not be testing what
             you think you are testing!)
What to do when assumptions are not met?

    Normality of the sample(s)
           If the deviation from normality is small, the t-test is robust to it, and we can
             still use it.
           If the deviation from normality is large, we can try transforming the data
             and see if the data become more normal. Examples of transformations
             include log, square root, inverse, etc.
           If the data cannot be transformed, we can use a non-parametric test instead
             (see next slides - and be careful with this... you might not be testing what
             you think you are testing!)

    Homogeneity of variances
           We can use Welch's t-test instead of Student's t-test.
Non-parametric tests

    A non-parametric (or distribution-free) test is a statistical test that does not
    assume that the data follow a particular distribution.
    As alternatives to the t-test, we can use the following non-parametric tests:

           Wilcoxon signed-rank test - for paired data or one-sample data
           Mann-Whitney U test - for unpaired data
Non-parametric tests

    A non-parametric (or distribution-free) test is a statistical test that does not
    assume that the data follow a particular distribution.
    As alternatives to the t-test, we can use the following non-parametric tests:

           Wilcoxon signed-rank test - for paired data or one-sample data
           Mann-Whitney U test - for unpaired data
    The idea of these two tests is very similar, and in R you can use the same
    function wilcox.test() to perform both tests.
    Wilcoxon: wilcox.test(x, y, paired = TRUE, ...)
    Wilcoxon, one-sample: wilcox.test(x, mu = 0, ...)
    Mann-Whitney: wilcox.test(x, y, paired = FALSE, ...)
The idea behind non-parametric tests

     Wilcoxon and Mann-Whitney tests are based on the rank of the observations.
     They do not assume a particular distribution of the data, but they do assume
     that the observations are independent and that the distribution of the
     observations is the same (or similar) in the two groups.
The idea behind non-parametric tests

     Wilcoxon and Mann-Whitney tests are based on the rank of the observations.
     They do not assume a particular distribution of the data, but they do assume
     that the observations are independent and that the distribution of the
     observations is the same (or similar) in the two groups.

     Non-parametric tests have less statistical power than the t-test, so they are less
     likely to detect a difference when there is one. However, they are more robust
     to deviations from normality and to outliers.

     IMPORTANT: these tests will tell you if the distribution of the two groups is
     different, not if the means are different, which is what you will be most
     interested in most of the time in biology.
How non-parametric tests work

      Mann-Whitney test:
             Combine all observations and rank
                 them from smallest to largest
             Sum the ranks in each group
             Calculate the test statistic U and
                 compare it to the critical value
                 (we're not going to do this by hand,
                 but R will do it for you!)
How non-parametric tests work

Mann-Whitney test:                        Wilcoxon test:

 Combine all observations and rank        Calculate the difference between
    them from smallest to largest             the two observations in each pair

 Sum the ranks in each group              Rank the differences from smallest
                                              to largest
 Calculate the test statistic U and
    compare it to the critical value       Sum the ranks of the positive
    (we're not going to do this by hand,      differences and the ranks of the
    but R will do it for you!)                negative differences

                                           Calculate the test statistic W and
                                              compare it to the critical value
Learning Objectives

      You should now be able to . . .

        Describe variants of the t-test
              1-tailed vs 2-tailed
              1- vs 2-sample
              Paired vs unpaired

        Choose an appropriate type of t-test for a given problem
        Describe and use non-parametric alternatives to the t-test



---

# FILE: W13_Planning_Analysis_Pipeline.md

# Week 13 — Planning a Data Analysis Pipeline


---

来源提取文件：`1.13_html.txt`


=== Slide 1 ===
2026-12-07

=== Slide 2 ===
Yay, data!

=== Slide 3 ===
Learning Objectives
 Describe different steps of the data analysis pipeline
 Understand the importance of data, privacy, patient protection and know some relevant frameworks
 Identify potential pitfalls in each step and good practices how to avoid them
 Consider a way to test a data analysis pipeline by generating synthetic data
 Understand the concept of open science, its benefits and challenges, relevant platforms, licensing issues

=== Slide 4 ===
PLANNING DATA ANALYSIS

=== Slide 5 ===
What is a data analysis pipeline?
 A data analytics pipeline is a structured process that collects, processes, and delivers data from various sources to a destination where it can be analyzed for insights. It is essential for organizations to manage and utilize their data effectively, enabling better decision-making and supporting business intelligence.
 Source 
 Absolutely essential in data driven research.
 Also important in hypothesis driven research, where there are multiple and/or complicated datasets.

=== Slide 6 ===
Why is it important to have a well designed data analysis pipeline?
 Systematic approach to data handling and analysis
 Documented and reproducible for yourself and others 
 Allows for mistakes to be spotted and corrected

=== Slide 7 ===
Data analysis planning framework

=== Slide 8 ===
Pipelines are OSEMN
 O – O btaining our data
 S – S crubbing / Cleaning our data
 E – E xploring / Visualising our data will allow us to find patterns and trends
 M – M odelling our data will give us predictive power as a wizard
 N – i N terpreting our data

=== Slide 9 ===
O btaining data
 Obtaining data is not only about sampling. It is even more about the data management .
 The data must be stored in a way that is
 Objective
 With minimal data loss
 Secure
 With informed consent
 Protecting privacy
 Easily processable

=== Slide 10 ===
Privacy protection
 Research participants, customers, etc. should be able to understand how their data stored and used
 Anonymisation is not always possible, but de-identification is
 Think about who has access to data, how long it is stored, what happens to it afterwards
 Be aware of government data regulations, such as the EU General Data Protection Regulation (GDPR)
 Research involving human participants or data needs ethics approval institution ethics boards, may also need special licences, e.g. when working with patient data
 Laws set minimum standards - think about the ethical implications of your work beyond that!

=== Slide 11 ===
Data management plans (DMP)
 Increasingly required in grant and research ethics applications
 Needs a description of data analysis pipeline
 Particular focus on data security, data sharing, privacy protection, ethics procedures
 Documentation and proper data analysis also important
 You can create a DMP by yourself: 
 https://dmponline.dcc.ac.uk/

=== Slide 12 ===
S crubbing/Cleaning Data 
 What’s wrong here?

=== Slide 13 ===
Of course you remember “Getting and Cleaning Data” earlier this semester, don’t you?

=== Slide 14 ===
Missing data
 Possible reasons
 Typos or errors
 Study dropout
 Possible solutions
 Data recovery
 Data censoring (survival analysis)
 Error-proof analytical methods (incomplete vs complete block design ANOVA)
 Complete case analysis
 Substitution of the missing values
 Fixed values (not always reasonable)
 Multiple imputations
 etc

=== Slide 15 ===
Numeric vs categorical data
 In many cases, you may need to consider changing numeric data into the categorical form. You may lose some information, but it may be still useful.
 Tumor grades :
 Grade X: Grade cannot be assessed (undetermined grade)
 Grade 1: Well differentiated (low grade)
 Grade 2: Moderately differentiated (intermediate grade)
 Grade 3: Poorly differentiated (high grade)
 Grade 4: Undifferentiated (high grade)
 Histopathology scores 
 And other scenarios
 National Cancer Institute, Tumor Grade

=== Slide 16 ===
E xploring Data 
 Summary statistics, plots, “looking at the data”

=== Slide 17 ===
What is wrong with the figure?

=== Slide 18 ===
Editing the data visualization plots after they were created
 Raster plots
 Raster graphics is easy to understand (pixels)
 It has serious limitations in how the images can be edited.
 R produces mostly raster plots (png, jpeg, tiff, etc). 
 Vector plots
 Vector images include the code to produce the image .
 Such images can be edited using appropriate software profoundly.
 An Adobe-compatible vector graphics device in R
 > library(svglite)
> svglite(filename = filename,
 width = ..., height = ...)
> par(
 mai = ...,
 ...
)
> plot(...)
... # Other stuff
> dev.off() 
 SVG plots can be the link between R and apps that can edit vector graphics – Adobe Illustrator, Inkscape, etc

=== Slide 19 ===
M odelling and i N terpreting Data 
 Hypothesis tests, regression, machine learning, model fitting, . . .

=== Slide 20 ===
How would you test a data analysis pipeline?

=== Slide 21 ===
Synthetic data can help you!
 You can create an imaginary dataset to test the pipeline. It can help address the following questions:
 Is my pipeline working as expected?
 Do my anonymisation/de-identification protocols work ok?
 Can I detect a difference when there is one and none when there is none?
 How big a dataset would I need? What format do I need the data in?
 How does my pipeline deal with problems outliers, incomplete data, typos etc.
 How long does my pipeline take to run?

=== Slide 22 ===
“Ivory tower” of the traditional academia
 https://szpylbert.com/tag/ivory-tower/ 
 https://en.wikipedia.org/wiki/Open_science 
 HAPPINESS, FREE, FOR EVERYONE, AND LET NO ONE BE FORGOTTEN
>
> Roadside Picnic, A. and B. Strugatsky
-->

=== Slide 23 ===
Open science becomes more and more popular
 What are advantages of open science?
 Can you think of times when open science conflicts with other considerations?

=== Slide 24 ===
Open science becomes more and more popular
 What are advantages of open science?
 Can you think of times when open science conflicts with other considerations?
 One of the important problems is licensing!

=== Slide 25 ===
Licensing
 If you share your software e.g. on GitHub, you need a license. Without a license, your code is automatically copyrighted, and nobody else can use it.
 If your code makes use of other people’s code, that may dictate what kind of license you can and can’t use.
 Choosing any license is better than having none. Use tools like https://choosealicense.com

=== Slide 26 ===
Licensing (for open software)

=== Slide 27 ===
Examples of the open license

=== Slide 28 ===
FINAL REMARKS

=== Slide 29 ===
Further reading
 OSEMN has a relatively limited approach and is not the only data analysis pipeline. Consider the following:
 CRISP-DM is more about data mining. It also incorporates AI-based tools into the workflow;
 SEMMA is relatively similar to CRISP-DM but it is more business oriented;
 Microsoft Team Data Science Process incorporates the teamwork aspect;
 Domino Data Labs Life Cycle;
 and others
 Some more useful links:
 https://www.datascience-pm.com/data-science-workflow/ 
 https://www.datascience-pm.com/osemn/

=== Slide 30 ===
Conclusion
 Now, you should be able to:
 Describe different steps of the data analysis pipeline
 Identify potential pitfalls in each step, and good practices to avoid them
 Understand the importance of data, privacy, patient protection, and know some relevant frameworks
 Understand the concept of open science, its benefits and challenges, relevant platforms, licensing issues

=== Slide 31 ===
THANK YOU FOR YOUR ATTENTION!

=== Slide 32 ===
Acknowledgements and Image credits
 This lecture uses materials from ADS2 lectures from previous years by Gedi Luksys and Melanie Steffan. Where not otherwise indicated, images are also from those lectures.
 Box plots. Melanie Steffan, CC BY-SA 3.0, 2019.
 Clipboard. By Schzmo, Public domain, via Wikimedia Commons
 Histogram. Melanie Steffan, CC BY-SA 3.0, 2017.
 Screenshot of a list of gene symbols in mice and humans. Melanie Stefan’s image, based on a figure from BR Zeeberg, J Riss, DW Kane, KJ Bussey, E Uchio, WM Linehan, JC Barrett & JN Weinstein 2004. Mistaken Identifiers: Gene name errors can be introduced inadvertently when using Excel in bioinformatics. BMC Bioinformatics 5,80.
 Spreadsheet. By Softwaregenius, CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0 , via Wikimedia Commons
 Student presenting data. By Yuuki Guzman and Agoston Tyll Okinawa Institute of Science and Technology, 2015.
 Tool for choosing an open-source license. Screenshot from https://choosealicense.com 
 Tidyverse license. Screenshot from https://tidyverse.tidyverse.org/LICENSE

=== Slide 33 ===
Dates can be troublesome 
 The same date (January 1 st 2025) can have very different fates!
 > # Default format -- Year-month-date
> certain_date <- as.Date("2025/01/01")
> 
> # Only the year, not century
> certain_date_2 <- as.Date("25/01/01")
> 
> # Western-country style -- day-month-year
> certain_date_3 <- as.Date("01/01/25")
> 
> certain_date - certain_date_2 
 Time difference of 730485 days 
 > certain_date - certain_date_3 
 Time difference of 739227 days 
 > certain_date 
 [1] "2025-01-01" 
 > certain_date_2 
 [1] "0025-01-01" 
 > certain_date_3 
 [1] "0001-01-25"

=== Slide 34 ===



---

# FILE: W14_Power_Analysis.md

# Week 14 — Power Analysis in R


---

来源提取文件：`ADS2_Lec_1.14_Power_analysis_in_R.txt`

Power analysis in R

   Applied Data Sciences 2, week 14
               Dmytro Shytikov

                           2026-12-14

                                dmytroshytikov@intl.zju.edu.cn
Learning objectives

At the end of this lecture you should be able to:
 Explain why type 2 statistical error should be avoided as well as type 1 statistical error.
 Describe the principles behind power analysis.
 Define statistical power and related concepts (e.g., effect size).
 Perform power analysis using R.
 Define the concept of pseudo-replication

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                                     2
STATISTICAL TESTS AND
TYPE I ERROR

2026-12-14  dmytroshytikov@intl.zju.edu.cn  3
Statistical test workflow

In a classical statistical test you...
1. Determine your test hypotheses.
2. Preprocess and summarize your data, choose a suitable test.
3. Check assumptions for the test.
4. Calculate a "test statistic";
5. Compare this test statistic with a "null distribution";
6. Calculate p-value;
7. Make inference.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                      4
Losing weight

data = read.csv(...)

head(data, 2)

   patient Conditions bmi

1           1 placebo 34.90

2           2 placebo 29.73

tail(data, 2)

     patient Conditions bmi

119         119  drug 25.67

120         120  drug 32.20

 How would we analyze these data?
       unpaired t-test

 What are our hypotheses?

       H0: difference between the groups = 0
       HA: difference between the groups  0

2026-12-14                                     dmytroshytikov@intl.zju.edu.cn  5
Running a test

test_result <- t.test(bmi ~ Conditions,
                                        data_ori,
                                        var.eq = TRUE)

test_result

Two Sample t-test

data: bmi by Conditions

t = 1.8562, df = 118, p-value = 0.06591

alternative hypothesis: ....

95 percent confidence interval:

-0.06336365 1.96003032

sample estimates:

mean in group placebo    mean in group
drug

            29.34033

28.39200

2026-12-14                       dmytroshytikov@intl.zju.edu.cn  6
Test results as an R variable

> str(test_result)                      test_result$statistic
List of 10                                          t

 $ statistic : Named num 1.86           1.856246
   ..- attr(*, "names")= chr "t"        test_result$parameter

 $ parameter : Named num 118             df
   ..- attr(*, "names")= chr "df"       118
                                        test_result$p.value
 $ p.value : num 0.0659                 [1] 0.06591309
 $ conf.int : num [1:2] -0.0634 1.96    test_result$stderr
                                        [1] 0.5108878
   ..- attr(*, "conf.level")= num 0.95
   [list output truncated]
 - attr(*, "class")= chr "htest"
   ...

2026-12-14  dmytroshytikov@intl.zju.edu.cn                     7
Calculating the p-value

              =   Parameter  =  1 - 2
                 Parameter      1-2

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.

 Our observed t-value is 1.856. How many values are
   higher or equal than it?

2026-12-14                             dmytroshytikov@intl.zju.edu.cn  8
Calculating the p-value

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.

Our observed t-value is 1.856. What is the
corresponding p-value?

Area under the curve can be found by using the
cumulative probability density function.

   pt(q = test_result$statistic,
        df = test_result$parameter,
        lower.tail = FALSE)

                   t

   0.03295655

 But does it agree with our hypotheses?
       We need to take into account values on the
         other side of the distribution.

2026-12-14  dmytroshytikov@intl.zju.edu.cn            9
Calculating the p-value

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.
 Our observed t-value is 1.856. What is the

   corresponding p-value?
 0.033 of area under the curve.
 Our hypothesis is 2-sided  the actual p-value is

   0.0659.
 When would we reject H0 at  = 0.05 (0.025 on each

   side)?

2026-12-14  dmytroshytikov@intl.zju.edu.cn            10
Calculating the p-value

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.
 Our observed t-value is 1.856. What is the

   corresponding p-value?
 0.033 of area under the curve.
 Our hypothesis is 2-sided  the actual p-value is

   0.0659.
 When would we reject H0 at  = 0.05 (0.025 on each

   side)?
 At the t-value of 1.9803.

2026-12-14  dmytroshytikov@intl.zju.edu.cn            11
Could there be an error?

2026-12-14  dmytroshytikov@intl.zju.edu.cn  12
Tests and reality

H0 was correct      Keep H0         Reject H0
H0 was wrong    True negative    False positive
                                 Type I error ()
                Correct result
                  (specificity)   True positive
                                 Correct result
                False negative    (sensitivity or

                 Type II error        power)
                       ()

Power = 1 -   ability to detect the difference given it
really exists

2026-12-14                       dmytroshytikov@intl.zju.edu.cn  13
STATISTICAL TESTS AND
TYPE II ERROR

2026-12-14  dmytroshytikov@intl.zju.edu.cn  14
Could we see the difference at all?

We will use the z-distribution for our case here.
(The actual power analysis uses a different
distribution. But if the sample size is large enough,
the t-distribution approaches the z-distribution.)

 We would reject H0 at  = 0.05 (0.025 on each side)
   at a z-value of 1.96. (qnorm(p = 0.975,
   lower.tail = T))

 But how would our distribution look under HA?
 We need to build the probability distribution (here, z-

   distribution) that corresponds to our hypothesis!

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 15
Could we see the difference at all?

We will use the z-distribution for our case here.
(The actual power analysis uses a different
distribution.)
 We would reject H0 at  = 0.05 (0.025 on each side)

   at a z-value of 1.96.
 But how would our distribution look under HA?
 We need to build the probability distribution (here, z-

   distribution) that corresponds to our hypothesis!
 Essentially, it is a z-distribution that is centered

   around the test statistic we observed (as the best
   estimate we have)  1.856.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 16
Could we see the difference at all?

Probability of HA can be determined as follows:

 Build a probability distribution that is centered
   around our observed t-value (1.856)  it is the best
   estimate we have!

 Determine the AUC of the part of this distribution that
   is  1.96.

 And it will be the probability of accepting HA (or
   rejecting H0)!

 It will be 0.459
       the corresponding R code is pnrom(q =
         1.96, mean = 1.856, lower.tail =
         FALSE)

 Is this a good probability?

 But what probability is good?

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 17
Could we see the difference at all?

Probability of HA can be determined as follows:
 Build a probability distribution that is centered

   around our observed t-value (1.856)  it is the best
   estimate we have!

 Determine the AUC of the part of this distribution that
   is  1.96.

 And it will be the probability of accepting HA (or
   rejecting H0)!

 It will be 0.459
       pnrom(q = 1.96, mean = 1.856,
         lower.tail = FALSE)

 Is this a good probability?
       The higher, the better.

 But what probability is good?
       0.8 is usually regarded as good enough.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 18
POWER AND TESTS

2026-12-14  dmytroshytikov@intl.zju.edu.cn  19
What affects power of the test?

1. Test thresholds;
Critical t-values for df = 4:

   qt(p=c(0.975,0.995,0.9975), df=4)
   [1] 2.776445 4.604095 5.597568

2026-12-14  dmytroshytikov@intl.zju.edu.cn  20
What affects power of the test?

1. Test threshold:
   # Critical t-values for df = 4:
   qt(p=c(0.975,0.995,0.9975), df=4)
   [1] 2.776445 4.604095 5.597568

2. Sample size;
   # T-distribution with different sample
   sizes
   qt(p = 0.975, df = c(4:6, 60))
   [1] 2.776445 2.570582 2.446912 2.000298

2026-12-14  dmytroshytikov@intl.zju.edu.cn  21
What affects power of the test?

1. Test threshold;
2. Sample size;
3. Effect size (non-centrality of the alternative t-

      distribution).

2026-12-14  dmytroshytikov@intl.zju.edu.cn            22
POWER ANALYSIS IN R

2026-12-14  dmytroshytikov@intl.zju.edu.cn  23
Losing weight

test_result

Two Sample t-test

data: bmi by Conditions

t = 1.8562, df = 118, p-value = 0.06591

alternative hypothesis: true difference in means between group placebo and group
drug is not equal to 0

95 percent confidence interval:

-0.06336365 1.96003032

sample estimates:

mean in group placebo mean in group drug

             29.34033            28.39200

2026-12-14                       dmytroshytikov@intl.zju.edu.cn                   24
Retrospective power analysis

our_sample <- ... # N for one group                Two-sample t test power
our_diff <-                               calculation
abs(diff(test_result$estimate))
our_sd <- ... # Pooled SD                                          n = 60
                                                            delta = 0.9483333
power.t.test(
   # observations per group                                      sd = 2.798248
   n = our_sample,                                  sig.level = 0.05
   # The observed difference
   delta = our_diff,                                        power = 0.4527043
   # SD of the difference                        alternative = two.sided
   sd = our_sd,
   # alpha                                NOTE: n is number in *each* group
   sig.level = 0.05,
   ###
   power = NULL, # the unknown parameter
   ###
   type = "two.sample",
   alternative = "two.sided"

)

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                      25
Sample size estimation

power.t.test(                                      Two-sample t test power
   # observations per group               calculation
   ###
   n = NULL, # unknown                                             n = 137.6416
   ###                                                      delta = 0.9483333
   # The observed difference
   delta = our_diff,                                             sd = 2.798248
   # SD of the difference                           sig.level = 0.05
   sd = our_sd,
   # alpha                                                  power = 0.8
   sig.level = 0.05,                             alternative = two.sided
   power = NULL, # the unknown parameter
   type = "two.sample",                   NOTE: n is number in *each* group
   alternative = "two.sided"

)

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                       26
Power vs sample size

group_size <- seq(60, 200, 10)
power_simul <- sapply(

   X = group_size,
   FUN = function(x) {

       power.t.test(
              n = x, delta = our_diff,
              sd = our_sd, sig.level = 0.05,
              power = NULL, type =

"two.sample",
              alternative = "two.sided"

          )$power
   }
)

plot(x = 2L:50L,
         y = power_simul,
         bty = "l",
         ...)

2026-12-14  dmytroshytikov@intl.zju.edu.cn    27
Common effect size measures

Effect size measures are indicators that quantify the magnitude of a difference or association, independent of
sample size. (Test statistics change depending on the sample size.)

 Plain difference and confidence interval: 1 - 2 (95% CI);

  Cohen's  d:    =  ; |1-2|

                     

  2  =           2  =  ; 
         2+(1+2-2)
                        

 Common Language Effect Size Statistic;

  point-biserial  =          =  2+2;
                        2+4

 Cohen's f (for ANOVA);

 and many, many more.

2026-12-14                                dmytroshytikov@intl.zju.edu.cn  28
Cohen's d as a commonly used effect
size indicator

Effect size measures are indicators that quantify the magnitude of a difference or association, independent of
sample size. (Test statistics change depending on the sample size.)

 Plain difference and confidence interval: 1 - 2 (95% CI);

  Cohen's  d:    =  ; |1-2|

                     

   0.2  small effect

   0.5  moderate effect

   0.8  large effect              |1 - 2|     -0.948
                                                2.798
                                =           =                =  -0.339

2026-12-14                         dmytroshytikov@intl.zju.edu.cn       29
Why making power analysis?

Pros:
 To estimate the sample size necessary for your experiment.
 To determine whether it is worth doing an experiment where sample size is forcedly limited. (To be done before

   collecting the data.)
 Important for grant applications.
 Post hoc power calculations can be used to determine the power of an experiment that has already been

   conducted. This has to be taken with extreme care as post hoc calculations can be misinterpreted easily. Some
   people argue you should never do post-hoc power analysis.

Cons:
 While increasing sample size generally increases power, this does not work indefinitely (e.g. increased cost with

   not much increase in power).
 Power analysis is based on certain assumptions, which may be wrong or inadequate.

2026-12-14  dmytroshytikov@intl.zju.edu.cn  30
PSEUDOREPLICATIONS

2026-12-14  dmytroshytikov@intl.zju.edu.cn  31
Testing a biomaterial in vitro

You want to check whether a certainly treated surface
facilitates cell adhesion.
You get two pieces of the glass covered with this
special surface coating.
You take 9 photos from each sample.
How many observations per type of materials do
you have? Do you need to do more trials?

2026-12-14  dmytroshytikov@intl.zju.edu.cn             32
Testing a biomaterial in vitro

You want to check whether a certainly treated surface
facilitates cell adhesion.
You get two pieces of the glass covered with this
special surface coating.
You take 9 photos from each sample.
How many observations per type of materials do
you have? Do you need to do more trials?
We have:
 two types of the surface coating and the same type

   of cells planted on them;
 9 observations per each sample.

2026-12-14  dmytroshytikov@intl.zju.edu.cn             33
Testing a biomaterial in vitro: results

You want to check whether a certainly treated surface
facilitates cell adhesion.
You get two pieces of the glass covered with this
special surface coating.
You take 9 photos from each sample.
How many observations per type of materials do
you have? Do you need to do more trials?
We have:
 two types of the surface coating and the same type

   of cells planted on them;
 9 observations per each sample.

2026-12-14  dmytroshytikov@intl.zju.edu.cn             34
Testing a biomaterial in vitro: results

You want to check whether a certainly treated surface
facilitates cell adhesion.

You get two pieces of the glass covered with this
special surface coating.

You take 9 photos from each sample.

How many observations per type of materials do
you have? Do you need to do more trials?

We have:

 two types of the surface coating and the same type
   of cells planted on them;

 9 observations per each sample.

Your actual sample size for the whole experiment is
N = 1.

Measurements are not independent. Cells are also
derived from the same culture.

2026-12-14  dmytroshytikov@intl.zju.edu.cn             35
Pseudoreplications and experiments

Pseudoreplication: the process of (maliciously or not) artificially inflating the number of samples or replicates in a
study by treating correlated observations as if they were independent.
Adapted from Wikipedia
Can we avoid it?

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                                                              36
Pseudoreplications and experiments

Pseudoreplication: the process of (maliciously or not) artificially inflating the number of samples or replicates in a
study by treating correlated observations as if they were independent.
Adapted from Wikipedia
Can we avoid it? Not always possible, not always needed
Try to make it working for you!
 Design your experiments better. Sometimes there is value in designs that may be prone to pseudoreplications
 Correctly report your sample size
 Correctly account for any correlated measure (you will see how in IBMS3!)

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                                                              37
FINAL REMARKS

2026-12-14  dmytroshytikov@intl.zju.edu.cn  38
Conclusions

Now, you should:
 Be aware of two types of statistical errors;
 Understand the importance of power analysis;
 Be able to determine power of the criterion you used in your study;
 Be able to estimate the effect size;
 Be able to estimate the sample size before the study;
 Understand why pseudoreplications require special treatment.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                             39
THANK YOU FOR
ATTENTION!

2026-12-14  dmytroshytikov@intl.zju.edu.cn  40
Noncentral t-distribution

            t-distribution (Assheton 2017)  Noncentral t-distribution (Cumming 2006)

2026-11-06                                  dmytroshytikov@intl.zju.edu.cn            41
Useful functions in R:

# One argument must be set to NULL
power.t.test(

   n = ..., # observations per group
   delta = ..., # observed difference
   sd = ..., # pooled SD
   sig.level = 0.05, # alpha
   power = NULL, # the unknown parameter
   type = "paired",
   alternative = "two.sided"
)

# Useful built-in functions
power.anova.test()
power.prop.test()
power.t.test()

# Useful packages
library(pwr)
library(Superpower)

2026-11-06  dmytroshytikov@intl.zju.edu.cn  42
Further reading and references

5 Complete Block Designs  ANOVA and Mixed Models. n.d. Accessed November 13, 2024.
https://people.math.ethz.ch/~meier/teaching/anova/block-designs.html.

Accurate Design of in Vitro Experiments  Why Does It Matter? - Paasp Network. n.d. Accessed December 7,
2024. https://paasp.net/accurate-design-of-in-vitro-experiments-why-does-it-matter/.

Assheton, Phil. 2017. "Understanding the Shape of the t-Distribution." In Maths, Meet Stats.
https://philassheton.blogs.lincoln.ac.uk/2017/01/30/understanding-the-shape-of-the-t-distribution/.

Cumming, Geoff. 2006. "How the Noncentral t Distribution Got Its Hump." Proceedings of the Seventh International
Conference On Teaching Statistics (ICOTS-7) (Salvador, Bahia, Brazil).
http://www.stat.auckland.ac.nz/~iase/publications/17/C106.pdf.

Ialongo, Cristiano. 2016. "Understanding the Effect Size and Its Measures." Biochemia Medica 26 (2): 15063.
https://doi.org/10.11613/BM.2016.015.

"What Is: Noncentral T-Distribution." n.d. In LEARN STATISTICS EASILY. Accessed November 13, 2024.
https://statisticseasily.com/glossario/what-is-noncentral-t-distribution/.

2026-12-14  dmytroshytikov@intl.zju.edu.cn  43



---

# FILE: W15_OpenBook_Coding_Challenge.md

# Week 15 — Preparing for the Open-Book Coding Challenge


---

来源提取文件：`lec115.txt`

=== Slide 1:  ===
2026-12-21

=== Slide 2: Learning outcomes ===
Learning outcomes
 At the end of this lecture you should be able to:
 Understand how to prepare for the final open-book coding challenge;
 Understand what we expect you to do;
 Understand how the marking is done;
 Improve your study skills;
 Practice open-book assessments.

=== Slide 3: GENERAL EXPLANATIONS ===
GENERAL EXPLANATIONS

=== Slide 4: What is the coding challenge and why are we doing this? ===
What is the coding challenge and why are we doing this?
 The coding challenge includes:
 3 problems (not just coding!); 25% each
 document everything in R Markdown 25%
 3 hours in total
 The Internet will be opened for anything that is allowed to be used in China
 Yet, you are not allowed to use your phones, external storage devices, or install apps.

=== Slide 5: How will the exam look? ===
How will the exam look?
 You will receive:
 A Windows computer with 2 monitors
 An password-protected archive with the exam materials
 The password will be revealed just before the beginning of the exam
 An RMD template that you need to rename with your roll number (see later).
 You need to submit
 A PDF file (preferably) with your answers and complete code (except anything that may deanonymize you).
 REMEMBER!
 No cheating
 The tasks are based on the course materials: lectures, practicals, problem sets 
 Do not forget to save the RMD file somewhere where you can find it easily and do not forget to save your progress from time to time!!!

=== Slide 6: Packages that are available on the computers in the computer class ===
Packages that are available on the computers in the computer class
 all basic packages
 tidyverse 
 dplyr 
 ggplot2 
 tidyr 
 stringr 
 lubridate 
 rmarkdown 
 knitr 
 tinytex 
 All tasks can be solved using just these basic libraries.
 Also, you should be able to install packages from https://cran.rstudio.com/ . You may ask to install additional packages before the exam.

=== Slide 7: What is allowed and what is not ===
What is allowed and what is not
 Allowed:
 To install external packages from the Internet ( https://cran.rstudio.com/ worked well);
 To access ADS2 materials from BB Learn (will be loaded on each PC as a ZIP archive);
 To access the Internet
 Bring your printed or handwritten (the preferred way) materials.
 Not allowed:
 To communicate with each other either in person, through chats, or any other means;
 To use your phone or other devices;
 To use external apps on the provided computer downloaded either from the Internet or from your USB drive;

=== Slide 8: EXAM QUESTIONS ===
EXAM QUESTIONS

=== Slide 9: What we expect from you and why: ===
What we expect from you and why:
 Our expectations 
 The reason for our expectations 
 You are able to handle data: import it, diagnose it briefly, and clean it if needed. 
 Data cleaning is an important part of your future work. We stressed its importance before. There was a very detailed tutorial about it. 
 You are able to make illustrative plots. 
 By year 2, you should know how to describe different types of data appropriately. Also, we had a profound training on data visualization. 
 You are familiar with the main analytical approaches discussed during the study period . 
 You were introduced to the respective approaches in all the details we could grant you including lectures, detailed solutions, and discussion with our course team. 
 You are able to produce nicely formatted and easy-to-read reports. We also expect a reasonable level of English 
 We do not expect your writing to be perfect, but it must be at least readable.

=== Slide 10: Topics you studied during this semester ===
Topics you studied during this semester
 R basics
 Probability basics and probability distributions
 The idea behind sampling and sampling distribution
 The idea behind hypothesis testing
 Data cleaning
 Data visualization
 t-test and alternatives (including the WMW U-test)
 R Markdown
 Understanding of the data analysis pipeline
 Power analysis

=== Slide 11: Plots are not that unique ===
Plots are not that unique

=== Slide 12: Plots are not that unique ===
Plots are not that unique

=== Slide 13: Look for the clues! ===
Look for the clues!
 Import the data and clean it to remove any inconsistencies (if they are available).
 Plot it in a way that addresses the question we are interested in.
 Choose the appropriate statistical test and explain your choice, formulate the correct hypotheses, and check assumptions for this test.
 … and name at least N possible ways in which the study could be improved or followed up on.
 … There is no need to do something .
 … Do this analysis in a certain way .

=== Slide 14: How to label your submission ===
How to label your submission
 You get an RMD template
 Write your roll number only in its title: xxxx.rmd . So, the knitted report will have the same name (but a different extension).
 Modify the author YAML argument in the header with your roll number only :
 ---
title: "ADS2 Coding Challenge 2"
author: "WRITE YOUR ROLL NUMBER HERE" # Only 4 digits
date: "Semester 1, 2025-26"
output: pdf_document
--- 
 Do not mention your name or ID anywhere in the document.

=== Slide 15: GETTING READY FOR THE EXAM ===
GETTING READY FOR THE EXAM

=== Slide 16: Simple data cleaning maneuvers ===
Simple data cleaning maneuvers
 Check for NAs ;
 Check for duplications;
 Check which values are in each column ( table() , unique() , any other ideas?);
 Convert to the wide format if applicable;
 Arrange and merge data if it looks reasonable;
 Make your data suitable for your analysis .
 If you see Check your data carefully , you should be careful about the data. It may require data cleaning.

=== Slide 17: How to describe continuous data ===
How to describe continuous data
 Variables 
 Plot 
 Independent: categorical 
 Boxplot 
 Data: unpaired 
 Whisker plot (+SD/SE/CI/IQR) 
 Strip chart 
 Independent: categorical 
 All above with the primary points that are linked 
 Data: paired 
 Histogram of the difference 
 Dependent: continuous 
 2D scatter plot or similar 
 Independent: continuous 
 A trend line would be helpful 
 Independent: categorical 
 Barchart 
 Table (with percentages) 
 Pie chart

=== Slide 18: How to deal with data ===
How to deal with data
 www.scibbr.com, Rebecca Bevans, 2020

=== Slide 19: Why do we want you to write statistical hypotheses? ===
Why do we want you to write statistical hypotheses?
 We want you to demonstrate that you understand how the respective test works, but not do it mechanically just because you heard it is used under these circumstances.
 Some approaches (bootstrapping) require you to understand what you are doing.
 In some cases, better results can be obtained if you use the one-sided hypothesis vs the two-sided one correctly .
 Source

=== Slide 20: How to discuss results? ===
How to discuss results?
 Formal summary of your results with some statistics, p-value (but not only the p-value), possibly, effect size estimate, and your conclusion.
 What do these data mean? Why do you think it means something good/bad?
 Are there any shortcomings in the study (apart from the sample size)? Was something not done? Is the mechanism of the effect clear? Are all the clinical covariates included in the explanation?
 Is the power of the study good enough? No? Why do you think so? Can you say how many replicates to add? Power analysis would make your words more convincing !
 Don’t write memoires. Be reasonably succinct. 
 www.uk.assignmentgeek.com

=== Slide 21: How to prepare for an open-book assignment? ===
How to prepare for an open-book assignment?
 You can look up anything, but you cannot look up everything!
 Have your code and lecture materials/notes where you can find them;
 Label code that did and didn’t work;
 Write good data-wrangling maneuvers;
 Make a hand-written “cheat sheet”, e.g. of frequently-used commands, statistical tests, and their assumptions, and plots;
 Bookmark what you can find in each of the allowed resources (remember to cite when using in assessment) ;
 Make sure you are familiar with the assessment instructions (check Blackboard Learn)

=== Slide 22: Learn to knit! ===
Learn to knit!
 Prepare a list of useful commands and knitr code chunks options.
 Be aware of the limitations of R Markdown and LaTeX.
 Got troubles?
 Check whether the .MD and .TEX files are generated at all (set keep_md: true or keep_tex: true in the RMD file header).
 Check whether these files include any weird symbols and correct them.
 Let me know. (It is quite unlikely that I will accept possible issues with knitting as an excuse.)
 Submit whatever you have (RMD? R? Any other output?).

=== Slide 23: FINAL REMARKS ===
FINAL REMARKS

=== Slide 24: Conclusions ===
Conclusions
 Now, you should understand:
 how marking is done;
 what we likely look at in your submission;
 what likely to expect during the exam;
 what likely to use in some situations;
 how to prepare for the exam;
 there will be an in-class test session.

=== Slide 25: THANK YOU FOR YOUR ATTENTION! ===
THANK YOU FOR YOUR ATTENTION!

=== Slide 26:  ===

