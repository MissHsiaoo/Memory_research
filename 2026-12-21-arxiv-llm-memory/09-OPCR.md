# Learning to Resist Poisoned Memories: An Empirical Analysis

[arXiv](https://arxiv.org/abs/2612.30670) · [官方 PDF](https://arxiv.org/pdf/2612.30670) · [本地 PDF](sources/2612.30670.pdf) · [日报](README.md)

- 首次提交 2026-12-18（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Wei, Qianshan、Zhang, Zheming、Li, Zechen、Wang, Jiaming、Yang, Xueliang、Zhu, Chunzheng、Zhou, Ziqi、Ruan, Kai、He, Jiaming、Zhu, Hanwei、Zhang, Qixin、Yu, Yi、Li, Qi
- 首页署名机构 中科院自动化所、国科大、吉林大学、东南大学、南京大学、蚂蚁集团、湖南大学、Duke、人大、南洋理工大学、武汉大学、VinUniversity
- 机构优先级 A2 · 直接相关 · 记忆安全、使用策略
- 依据为 9 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

训练智能体在检索到不可靠记忆时降低对它的依赖。

## 2. 方法与实验设计

第4页将当前策略轨迹的反事实反馈用于训练后置反思，部署时移除反思。第6页表1区分检索、行为与任务层面的失败，并比较外部过滤器。

## 3. 论文结论

在 AgentPoison 和 MINJA 评测中作者观察到错误记忆对行为的影响减弱，干净任务表现总体保持。各层指标的改善并不一致。

## 4. 可能影响

可以在读取后单独评估模型是否恰当采纳证据。

## 5. 批判性思考与复现建议

过滤器控制可见性，策略训练改变使用方式。若模型学会一律忽略历史，也会显得更稳健。建议加入只有正确历史才能回答的对照题。

## 6. 证据可信度 3/5

按阶段报告指标便于诊断。有限任务和两类测试不足以覆盖长期分布变化。
