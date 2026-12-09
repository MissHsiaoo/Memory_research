# 13. Beyond the Calibration Window: Memory-Length-Aware State Pruning for Linear Attention

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.12939) · [官方 PDF](https://arxiv.org/pdf/2612.12939) · [仓库 PDF](pdfs/2612.12939.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Sangheon Lee, Hyuk-Jae Lee
- 机构：Seoul National University
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：研究型高校/实验室
- 研究标签：latent memory；linear attention；state pruning
- PDF 核验：15页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

指出短校准窗口会低估长记忆头的重要性，从而在状态裁剪时误删负责远期检索的容量。

## 2. 怎么做、实验如何设计

根据每个头的记忆长度与校准窗口估计被观察到的时间贡献，校正头间 Fisher 分数，保留头内排序。主模型 GDN 1.3B：128份 FineWeb-Edu 文档，每份2048 token；比较30/40/50%保留率、DRRQR及其恢复微调、未校正 Fisher 与32K校准参考。测试 FDA、SWDE、SQuAD、TriviaQA、NQ、DROP，另测 RULER2K、困惑度和7项零样本任务。

## 3. 结论：论文直接证据

30%保留率下，六任务平均检索准确率38.88，未校正 Fisher 为33.80，DRRQR为20.06；32K Fisher为38.86。RULER2K仍低于完整模型40.75 vs 47.10。A100、batch256时报告2.03倍解码加速；Qwen3.5-2B有迁移结果。

## 4. 未来影响：本报告推断

推断：压缩 latent memory 应检查长跨度检索，而不能仅用困惑度证明记忆无损；校准样本长度本身是方法的一部分。

## 5. Critical thinking：本报告分析与复现实验建议

几何平均衰减近似可能漏掉输入依赖的长尾记忆事件。32K参考来自另一组满足长度条件的文档，长度与文档分布有耦合。加速受批大小、硬件、CUDA graph设置影响。建议同一长文截取多窗口、匹配校准token总量，并在真实多轮偏好更新和小批量推理中复测。

## 6. 可信度判断

**4/5。** 已读校正方法、实验设置及表1。优点是分离容量分配与通道选择、同时报告检索和语言指标；局限是主实验模型规模与长程任务覆盖有限。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
