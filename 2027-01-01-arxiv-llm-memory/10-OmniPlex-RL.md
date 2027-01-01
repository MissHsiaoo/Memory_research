# OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning

[arXiv](https://arxiv.org/abs/2612.50992) · [官方 PDF](https://arxiv.org/pdf/2612.50992) · [本地 PDF](sources/2612.50992.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Luo, Haoran、Wu, Shangyang、Zhu, Ziyue、Lin, Qika、Wang, Jiapu、Luo, Siqiang、Tuan, Luu Anh
- 首页署名机构 南洋理工大学、北京邮电大学、NUS、南京理工大学、VinUniversity
- A2 · 直接相关 · 多模态记忆、上下文压缩

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

在上下文耗尽前分段，并保留访问原始观察的途径。

## 方法与实验

用超图记录观察与重开媒体的调用，每段单独训练并按模态维护移动基线。第6页表2在12项任务测试，其中5项留出。

## 论文结论

平均词元 F1 为27.0，比最强对照高4.5分。

## 可能影响

长期助手可把媒体访问路径保留在压缩记录里。

## 批判性思考与复现建议

比一次性摘要更依赖源媒体持续可用。随机使链接过期，测回答质量、重试调用和拒答校准。

## 证据可信度 3/5

含留出任务，但表中三次评测来自同一次训练，不能估计训练方差。
