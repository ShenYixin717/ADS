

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
