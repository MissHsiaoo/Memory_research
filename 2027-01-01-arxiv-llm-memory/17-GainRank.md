# GainRank: Marginal-Gain Reranking for Deep-Research Agents

[arXiv](https://arxiv.org/abs/2612.49492) · [官方 PDF](https://arxiv.org/pdf/2612.49492) · [本地 PDF](sources/2612.49492.pdf) · [日报](README.md)

- v1 提交于 2026-12-30（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Chen, Haodong、Wang, Shuai、Zhuang, Shengyao、Zuccon, Guido、Leelanupab, Teerapong
- 首页署名机构 昆士兰大学、Keenable.ai
- A2 · 弱相关但具启发性 · 检索记忆、边际增益

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

让搜索智能体优先读取尚未覆盖的相关证据。

## 方法与实验

离线用 Qwen3.5-27B 标注相关性和覆盖度，以相关性乘未覆盖概率训练交叉编码器。第5页比较无重排和相关性重排。

## 论文结论

Tongyi 配四种首阶段检索器时，相对无重排，InfoSeek-Eval 和 BrowseComp-Plus 平均提高7和8个百分点。

## 可能影响

记忆召回可根据已读证据动态分配预算。

## 批判性思考与复现建议

相比只看相关性，已访问未必已理解。把访问记录与实际引用分开，测试需要重读才能纠错的问题。

## 证据可信度 4/5

跨检索器实验和历史消融有支持力。离线覆盖判断可能继承教师偏差。
