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
