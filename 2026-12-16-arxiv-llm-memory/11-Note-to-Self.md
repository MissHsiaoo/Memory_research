# 11. Note to Self: Grounded Entity Memory for Conversational ASR

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.23471v1)；[官方 PDF](https://arxiv.org/pdf/2612.23471v1)；[仓库 PDF](papers/2612.23471.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Puri, Shanil、Jin, Woojeong、Siriwardena, Yashish M.、Tseng, Cindy、Billa, Jayadev、Laud, Tanmay、Sang, Mufan、Watanabe, Shinji、Mukherjee, Subhabrata。
- 机构：Hippocratic AI；Carnegie Mellon University。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：直接相关；conversational memory；speech personalization。
- 阅读证据：可访问完整官方 PDF，共 12 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**让冻结语音识别器把自身识别出的实体写入记忆，再用当前音频检索相关实体的软 token。

## 2. 怎么做、实验如何设计

**论文证据：**训练 read adaptor 与 acoustic retrieval head，冻结识别器；区分 GT store、检索误差和自写 HWM。Fisher 78 对话、AgentCalls 582 通话、TEDLIUM 15 演讲等，含噪声、流式和第二种 Canary-Qwen 骨干；以会话/录音为单位做配对 bootstrap。

## 3. 结论

**论文证据与适用边界：**Fisher clean WER 从 10.40 降至 9.04，AgentCalls 从 12.00 到 11.28；直接回灌识别文本反而可能恶化。软记忆读取效果不应与使用真实转写的上界混淆。

## 4. 未来影响

**评析/推断：**说明个性化记忆可通过声学而非纯文本相似度访问，有望缓解持续会话中的专名错误。

## 5. Critical thinking

**评析与复现建议：**每个骨干只有一个训练种子，部分比较臂来自不同 checkpoint；实体提取规则偏英语，写入错误仍会传播。建议跨语言、口音和长会话测错误实体寿命，严格统一 checkpoint，并检验重复写门限对新实体首次出现的影响。

## 6. 可信度判断

**4/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。证据覆盖较充分，但缺少本次独立复现，结果仍是作者报告。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
