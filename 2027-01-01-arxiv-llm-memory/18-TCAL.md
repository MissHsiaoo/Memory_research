# When Memory Misleads: Learning Task-Conditioned Applicability for Reliable Conversational Memory

[arXiv](https://arxiv.org/abs/2612.50226) · [官方 PDF](https://arxiv.org/pdf/2612.50226) · [本地 PDF](sources/2612.50226.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Huang, Beichen、Li, Zongxi、Xie, Haoran
- 首页署名机构 香港岭南大学
- B 黑马/启发性补充 · 直接相关 · 对话记忆、适用性

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

判断相关旧记录在当前任务中能否继续使用。

## 方法与实验

按任务过滤并标注记忆，另核查偏好撤回。第5页表1覆盖四个基准9076项任务，测试两种语言模型。

## 论文结论

Qwen3.5-27B 在 BenchPreS 上误用率从76.5%降至2.8%，恰当使用率达83.6%。

## 可能影响

可将不应使用的记忆作为单独负例集。

## 批判性思考与复现建议

单看相似度难区分所有者。固定候选池，交叉替换说话人和撤销时间，同时报告误用与遗漏。

## 证据可信度 4/5

同时检验误用和正确使用，避免全部拒绝的假提升。第9页指出读取过滤无法补回未召回的撤销证据。
