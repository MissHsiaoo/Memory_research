# 10. Don't Restart the Loop: Carrying State in Looped Diffusion Language Models

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.24815v1)；[官方 PDF](https://arxiv.org/pdf/2612.24815v1)；[仓库 PDF](papers/2612.24815.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Angelis, Emmanouil、Höppe, Tobias、Pauline, Vincent、Nadimpalli, Kalyan Varma、Bauer, Stefan。
- 机构：Helmholtz AI；Technical University of Munich；Munich Center for Machine Learning。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：直接相关；diffusion LLM；latent state carry。
- 阅读证据：可访问完整官方 PDF，共 24 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**研究去噪步之间同时保留输出隐藏状态/预测与循环层内部状态，避免每轮从头计算。

## 2. 怎么做、实验如何设计

**论文证据：**分别测试水平 carry 和垂直 loop-state reuse 及组合；从头训练参数/数据匹配的 370M、1.3B 模型，370M 有三种子和等计算基线。生成实验覆盖 170M 无条件生成及 1.3B GSM8K 1319 题，控制采样熵并比较不同 loop/denoising 步数。

## 3. 结论

**论文证据与适用边界：**匹配参数和训练 tokens 时循环模型改善 ELBO 与推理任务；横向 carry 在较多去噪步时更有效，纵向复用可减少循环次数。小模型的推理提升不能直接外推到大规模聊天模型。

## 4. 未来影响

**评析/推断：**为 diffusion LLM 的工作记忆提供清晰的双轴状态复用设计，也给预算匹配消融提供范式。

## 5. Critical thinking

**评析与复现建议：**1.3B 从头预训练只有一个种子，后续分支种子不等于独立预训练重复；GSM8K 的生成长度与解码约定限制结论。建议比较固定端到端 FLOPs/延迟的最佳 AR 与 diffusion 基线，测错误 carry 的累积和自适应重置策略。

## 6. 可信度判断

**4/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。证据覆盖较充分，但缺少本次独立复现，结果仍是作者报告。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
