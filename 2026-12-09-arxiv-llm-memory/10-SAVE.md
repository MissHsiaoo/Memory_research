# 10. Interruption Is Negative Help: A Saved-Effort Currency for Proactive Personalized Assistance

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.12824) · [官方 PDF](https://arxiv.org/pdf/2612.12824) · [仓库 PDF](pdfs/2612.12824.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Yixin Su, Zhiyuan Ma, Bing Tian Dai, Yuhua Li, Yueguo Chen, Rui Zhang
- 机构：华中科技大学；Singapore Management University；中国人民大学
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：研究型高校/实验室
- 研究标签：personalization；主动助手；多目标成本权衡
- PDF 核验：16页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

把主动帮助与打扰统一换算成节省的操作步数，学习应该提前执行多长的动作前缀。

## 2. 怎么做、实验如何设计

定义 r(K)=min(K,D)−c·max(K−D,0)，D 是预测动作与实际日志一致的前缀长度。学习前缀存活概率 q_k，当 q_k>c/(1+c) 时执行。采用 FingerTip 20K、CASAS、AndroidControl 日志，按用户/住户/app 分簇，时间切分验证与冻结测试；同一预测器比较置信度门控、直接奖励回归及存活模型，2000 次整簇 bootstrap。默认最多提前执行2步。

## 3. 结论：论文直接证据

作者报告 SAVE-H 相比 step-confidence gate 每100决策点多节省5.5、8.6、13.6步（分别对应 FingerTip、CASAS、AndroidControl）。两个 GUI 数据集与直接奖励回归的差异置信区间跨零；CASAS 优势为1.7步 [1.0,2.7]。这些是离线回放的建模收益。

## 4. 未来影响：本报告推断

推断：个性化记忆的价值可按实际减少的用户工作量衡量，并把误用记忆造成的撤销负担纳入同一目标。

## 5. Critical thinking：本报告分析与复现实验建议

日志中的后续动作不等于助手介入后的反事实行为。CASAS 灯光事件只覆盖全部冻结点的1.9%，不能将房间预测等价为真实自动化效益。AndroidControl 主预测器能使用后续其他 episode，另有 validation-only 敏感性实验。最优性依赖前缀匹配、校准概率及撤销成本模型；建议在线随机实验、异质撤销成本与用户长期偏好漂移评估。

## 6. 可信度判断

**4/5。** 已读决策公式、方法、实验协议与6.1–6.3结果。优点是成本显式化、分簇区间及强回归对照；局限是离线代理指标与因果效益尚未验证。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
