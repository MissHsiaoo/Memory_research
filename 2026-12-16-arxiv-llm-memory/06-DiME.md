# 06. Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.24873v1)；[官方 PDF](https://arxiv.org/pdf/2612.24873v1)；[仓库 PDF](papers/2612.24873.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Jin, Chen、Xu, Kexin、Rahmani, Hossein A.、Saeidi, Mozhgan、McGregor, Colleen、Lee, Chloe Hyun-Jung、Fawkner-Corbett, David、Lee, Chaeeun、Zhou, Meng、Zhao, Liqun、Park, Jamie Albert、Malhotra, Yishu、Saseendran, Amrutha、Yilmaz, Emine、Oglic, Dino、Diethe, Tom、Rands, Chris、Arredondo, Sergio、De Baets, Greet、Muthas, Daniel、Marks, Daniel J. B.、Alexander, Daniel C.、van der Schaar, Mihaela、Antanaviciute, Agne、Tanno, Ryutaro、Teare, Philip。
- 机构：AstraZeneca；Oxford；UCL；Cambridge；Edinburgh；Pathos AI。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：直接相关；scientific agent memory；continual improvement。
- 阅读证据：可访问完整官方 PDF，共 46 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**让科学代理从分析过程提炼、筛选并复用可读的方法论记忆，以支持跨调查的持续改进。

## 2. 怎么做、实验如何设计

**论文证据：**以经验反思、原则提炼、信任筛选和下一轮复用形成闭环。正文区分无标签反复研究的 agentic 生物问题与每答一题后揭示标签的单次推理任务；在六个基准比较无记忆、ACE、ReasoningBank，并测试跨 harness/model 与数据切分迁移，另做 Crohn 病数据分析及独立队列验证。

## 3. 结论

**论文证据与适用边界：**BioMysteryBench v11 的 90 题中，Opus 5.5 经 24 轮达到 85.6%；其他基准和迁移也报告收益。但反复访问同一问题的提升与一次性泛化需要分开解释。

## 4. 未来影响

**评析/推断：**可读且可审计的方法论记忆，可能成为研究代理积累分析规范的载体；这比只存最终答案更具复用潜力。

## 5. Critical thinking

**评析与复现建议：**不能把所有实验称为无标签学习：单次基准会揭示标签，弱模型也会借助更强模型写原则。内部 AzBioBench 不公开，独立复现受限；药物靶点提名并非临床疗效证据。建议严格跨问题时间切分、剥离答案选择记忆，报告多轮累计成本，并让盲审专家检查错误原则的保留率。

## 6. 可信度判断

**4/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。证据覆盖较充分，但缺少本次独立复现，结果仍是作者报告。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
