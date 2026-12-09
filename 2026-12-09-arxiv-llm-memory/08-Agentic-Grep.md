# 08. Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.13150) · [官方 PDF](https://arxiv.org/pdf/2612.13150) · [仓库 PDF](pdfs/2612.13150.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Yicheng Tao, Jun Araki, Lukas Lange
- 机构：Carnegie Mellon University；Bosch Research North America
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：一流高校/研究机构参与
- 研究标签：检索记忆；上下文去重；工具轨迹
- PDF 核验：18页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

以任务轨迹重排grep命中，减少无关和重复代码上下文。

## 2. 怎么做、实验如何设计

从后续查看、编辑、测试和最终补丁构造加权反馈，按grep动作平衡训练样本；使用当前轨迹及已展示位置去重。训练挖掘排除LocBench和SWE-bench仓库。评估LocBench560题和SWE-bench Verified500题，消融用固定100题。

## 3. 结论：论文直接证据

LocBench估算成本降至plain grep的40.3%，模型调用减少42.2%；SWE-bench Verified用少10%的token解决更多问题。

## 4. 未来影响：本报告推断

推断：以任务轨迹重排grep命中，减少无关和重复代码上下文。这一设计可作为后续记忆系统的组件；能否迁移到真实长期用户任务仍需独立检验。

## 5. Critical thinking：本报告分析与复现实验建议

后续查看并不代表真正有用；补丁位置是结果相关信号而不是必要因果证据。应测试错误补丁、重命名、跨语言和持续编辑后重复标记失效，比较等候选数量和等token预算。

## 6. 可信度判断

**4/5。** 已核验PDF署名并阅读方法及实验相关材料；未独立运行代码。方法与实验描述是论文证据，影响和复现实验建议为本报告推断。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
