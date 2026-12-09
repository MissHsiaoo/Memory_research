# 11. Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.12383) · [官方 PDF](https://arxiv.org/pdf/2612.12383) · [仓库 PDF](pdfs/2612.12383.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Jiaxi Li, Huaqin Zhao, Zhisheng Qi, Haowen Xu, Bing He, Zhongzhi Li, Ninghao Liu, Yu Wang, Jin Lu
- 机构：University of Georgia；Georgia Institute of Technology
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：一流高校/研究机构参与
- 研究标签：失败记忆；技能修复；自演化
- PDF 核验：21页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

从成功轨迹抽取技能，并逐步反向追踪失败以定向修复技能和调用策略。

## 2. 怎么做、实验如何设计

先对照任务与终态初始化多项失败，再逐动作标注ATTRIBUTE或PASS，用局部前后状态判断原因；不是数学梯度反传。将缺陷分成技能错误、调用错误和原始动作错误。评估WebArena-verified及AppWorld。 WebArena-verified用764个单站点任务，GPT-4.1/Qwen3.5-9B；AppWorld用Haiku5.5，Normal/Challenge独立在线库，官方evaluator在每题后提供更新反馈。

## 3. 结论：论文直接证据

论文报告最强基线之上最高10.3点网页成功率、12.0点任务和7.9点场景完成率提升；这些是特定配置最大值。

## 4. 未来影响：本报告推断

推断：将失败经验用于修补技能适用条件和内部步骤，而非只增加警告文本，值得用于持续演化技能库。

## 5. Critical thinking：本报告分析与复现实验建议

自然语言反向推理不等于因果识别，错误归因会污染技能库。需要对同一失败做真实重放干预、等反思token预算和错误反馈鲁棒性实验；无ground truth时效果需单独测。 在线测试流会利用前面测试任务的官方反馈，需与冻结库零反馈泛化严格区分；这不等于一次性零样本评测。

## 6. 可信度判断

**3/5。** 已核验PDF首页署名，阅读方法、实验设置与部分主要结果；未逐项复核全部附录或运行代码。优点是给出明确对照与实验协议；局限和需复测的关键条件见第5节，当前评分保持3/5。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
