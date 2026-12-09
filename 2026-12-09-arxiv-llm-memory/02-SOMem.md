# 02. Guarding Memory Validity: Learning Joint Schema and Content Maintenance for Trustworthy Self-Evolving Agents

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.12580) · [官方 PDF](https://arxiv.org/pdf/2612.12580) · [仓库 PDF](pdfs/2612.12580.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Zheng Jia, Mengke Chen, Kangliang Liu, Yuhan Ye, Chen Liu, Xiaohong Weng, Xinran He, Huanmin Xu, Qiutong Pan, Haiwei Wang, Min Zhong, Xianwei Xue
- 机构：复旦大学；Baidu；中国人民大学；清华大学
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：一流高校/研究机构参与
- 研究标签：记忆维护；版本；自演化
- PDF 核验：19页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

联合学习记忆结构与内容维护，减少错误更新在长期交互中持续传播。

## 2. 怎么做、实验如何设计

目录—属性—条目三层表示，条目标注active/history/pending；策略提出结构更新和supersede/correct/conflict等关系，确定性执行器更新状态。SCOPO使用中间状态的语义有效性和结构健康奖励训练。 主实验统一 Qwen3-4B，BEAM 100K/500K/1M及 LoCoMo；597条SFT和60条RL轨迹，另加2390短问答；4096 token分块，每4块维护。对照包括相同流水线未训练 SOMem-Base。

## 3. 结论：论文直接证据

BEAM Overall为62.84/59.55/55.88，相比最强基线领先7.39/4.20/0.39点，长至1M时优势明显缩小。LoCoMo加权平均48.00 vs RAG47.04。Top30%属性阅读减少57%查询上下文，保留97%分数；9B未训练迁移时 Overall仍低于A-Mem，不能据此宣称所有骨干最优。

## 4. 未来影响：本报告推断

推断：联合学习记忆结构与内容维护，减少错误更新在长期交互中持续传播。这一设计可作为后续记忆系统的组件；能否迁移到真实长期用户任务仍需独立检验。

## 5. Critical thinking：本报告分析与复现实验建议

结构健康奖励可能偏好紧凑但遗漏长尾事实的schema。应分离版本化存储、维护策略、RL奖励的贡献，测试长期未决冲突、错分属性和来源撤销。资源注明接收后开放，当前可复现性有限。 资源注明接收后公开，当前复现门槛仍在。LoCoMo使用1986题含对抗类别，不可直接与删掉该类别的论文F1横比。9B迁移仅是未训练版本；英文文本与树形schema限制复杂跨域关系。

## 6. 可信度判断

**4/5。** 已读方法、实验4.1–4.3、表2–5与局限开头。优点是同骨干、未训练流水线对照、版本/维护消融；局限是单主骨干、规模增大优势缩小与资源尚待公开。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
