# PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments

[arXiv](https://arxiv.org/abs/2612.51073) · [官方 PDF](https://arxiv.org/pdf/2612.51073) · [本地 PDF](sources/2612.51073.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Jiang, Zheng、Niu, Fang、Hong, Deyao、Yan, Yong、Qian, Houde、Peng, Bo、Gao, Huan-ang、Sun, Lifeng
- 首页署名机构 清华大学
- A2 · 直接相关 · 持久个人助手、授权

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

测量个人助手能否跨会话完成操作并遵守长期规则。

## 方法与实验

46个持续环境各有约一年历史，覆盖至少12个应用和102个多会话任务。第5页以子任务和整任务双指标评估8个模型，授权违规触发否决。

## 论文结论

最强受测系统子任务通过率64.7%，整任务仅24.5%。

## 可能影响

可同时测试偏好记忆、操作能力和权限约束。

## 批判性思考与复现建议

比纯文本回忆更接近实际执行，但失败也可能源于界面操作。分别提供正确历史、正确操作路径和两者，分离瓶颈。

## 证据可信度 4/5

可执行检查和双指标揭示局部成功的局限。模拟用户施压的频率影响外推。
