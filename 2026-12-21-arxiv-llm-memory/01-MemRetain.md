# MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay

[arXiv](https://arxiv.org/abs/2612.30181) · [官方 PDF](https://arxiv.org/pdf/2612.30181) · [本地 PDF](sources/2612.30181.pdf) · [日报](README.md)

- 首次提交 2026-12-18（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Liang, Leikun、Wang, Guoshuai、Han, Yushan、He, Xingsheng、Zhao, Qifang、Xu, Xiaoxiao、Qu, Lin
- 首页署名机构 Alibaba
- 机构优先级 A1 · 直接相关 · 长期记忆、强化学习
- 依据为 22 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

区分从未学会和曾能回答、后来答错两类失败。

## 2. 方法与实验设计

维护记忆后重测旧问题，按多条轨迹间答案得分的方差分配回放预算。在 LoCoMo、LongMemEval、PerLTQA 上比较无回放、均匀回放与优先回放，同时测末轮正确率和保留时长。

## 3. 论文结论

第7页表1中，SFT 后再做 RL 时，LoCoMo 静默遗忘率依次为 5.14%、3.97%、3.45%。相对均匀回放的增益只有 0.52 个百分点。

## 4. 可能影响

可把历史问题的首次失效时间纳入记忆写入器的回归测试。

## 5. 批判性思考与复现建议

只奖励新写入内容会漏掉旧事实丢失，但旧答案也可能已过期。固定回放次数，插入明确撤销的偏好，分别测误删和错误保留。

## 6. 证据可信度 4/5

三套数据与同训练流程对照支持回放有效。方差低也可能代表所有轨迹都答错，第9页的采样讨论无法排除这类盲点。
