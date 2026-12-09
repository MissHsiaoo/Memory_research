# 17. Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.11911) · [官方 PDF](https://arxiv.org/pdf/2612.11911) · [仓库 PDF](pdfs/2612.11911.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-07，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Haoyu Zhao, Shanrui Xie, Xingyao Lin, Pin Tang, Xudong Wang, Guibin Zhang, Yeying Jin, Ziyi Ye, Shuicheng Yan
- 机构：National University of Singapore；复旦大学；上海交通大学
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：研究型高校/实验室
- 研究标签：in-context learning；具身示范记忆；弱相关但具启发性
- PDF 核验：21页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

研究机器人是否真正遵循上下文示范，而不是只做到最终目标。让动作分支直接读取示范的语义视觉token，并按预测的未来状态检索示范帧。

## 2. 怎么做、实验如何设计

冻结 DINOv2 表示，加入 Demo Cross-Attention 与 Foresight Indexing。RoboKata-Bench 五个轴各5任务、每任务10试次、3种子；物体/轨迹/抓取点要求随示范改变，视角/环境要求不变。严格成功同时要求经过有序路点。另测6个 RoboTwin2.0留出任务、IG-10K C15的5个留出任务和3个真机任务。

## 3. 结论：论文直接证据

严格成功率从 Zero-WAM 的51.2%升至63.2%，普通任务成功率却接近（81.6%与80.4%），说明指标会遮蔽示范利用差异。RoboTwin2.0为54.3% vs45.0%；IG-10K仅7.5% vs5.5%，低于文本条件模型12%。真机 Push-T 从28%降至24%，画勾从16%升至32%。

## 4. 未来影响：本报告推断

推断：可将更换、倒放、打乱示范的干预迁移到 agent memory 测试，区分检索到记忆与真正使用记忆。本文不是长期用户记忆系统。

## 5. Critical thinking：本报告分析与复现实验建议

新自建基准偏重路点忠实性，不能替代通用控制能力。部分公开基线采用文字而非示范，输入条件不一致；真机每任务25试次样本少。建议对同样token预算的示范检索、错误示范拒绝和多次交互记忆进行对照。

## 6. 可信度判断

**4/5。** 已读方法、实验4.1–4.3与表1–8。优点是反事实示范干预及明确分母；局限包括真机规模、任务覆盖与输入条件差异。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
