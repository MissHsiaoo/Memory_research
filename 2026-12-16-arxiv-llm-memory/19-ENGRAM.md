# 19. ENGRAM: Associative Recall for Prolonged Test-Time Adaptation

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.24945v1)；[官方 PDF](https://arxiv.org/pdf/2612.24945v1)；[仓库 PDF](papers/2612.24945.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Mahapatra, Dwarikanath、Das, Abhijit、Roy, Sudipta、Ge, Zongyuan、Yang, Jiancheng、Li, Xiaoxiao、Razzak, Imran、Bozorgtabar, Behzad。
- 机构：Khalifa University；MBZUAI；Monash；Aalto/ELLIS；UBC/Vector；Aarhus；UNSW（署名见 PDF）。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：弱相关但具启发性；continual learning；associative recall。
- 阅读证据：可访问完整官方 PDF，共 38 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**用关联记忆召回过去适应过的参数更新，帮助测试时适应系统应对反复出现的分布。

## 2. 怎么做、实验如何设计

**论文证据：**从固定编码器统计构造地址，以低秩 U、M 保存参数变化，并用残差补偿保持连续性；不为每域单独保存优化器。CIFAR-10/100-C、ImageNet-C 15 类 severity-5 扰动重复 20 次，固定/变化顺序，五个配对种子，并扩展至 100 次回访及地址质量、写入规则等消融。

## 3. 结论

**论文证据与适用边界：**对同 host ReservoirTTA 的 30 组比较有 26 组显著改善，另外四组无显著差异。CIFAR-100-C 长回访收益在 basis 达到 64 方向上限后仍保留。

## 4. 未来影响

**评析/推断：**对用户偏好或任务分布周期性回归，召回既有参数适应可能比每次重新学习更有效，但这是待验证的 LLM 推断。

## 5. Critical thinking

**评析与复现建议：**证据主要是视觉扰动，固定特征地址能否区分语言用户/任务未知；相似地址可能引起错误参数召回。建议在语言风格/任务交替流上固定状态预算，测首次回访质量、地址碰撞和遗忘，并与 LoRA 专家库做公平比较。

## 6. 可信度判断

**4/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。证据覆盖较充分，但缺少本次独立复现，结果仍是作者报告。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
