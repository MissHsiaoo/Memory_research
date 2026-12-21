# EvoLog: Tracking Knowledge Evolution with Logs for Retrieval-Augmented Generation

[arXiv](https://arxiv.org/abs/2612.30707) · [官方 PDF](https://arxiv.org/pdf/2612.30707) · [本地 PDF](sources/2612.30707.pdf) · [日报](README.md)

- 首次提交 2026-11-05（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Ren, Yuan、Zhou, Gang、Yang, Nan、Li, Feifei、Liao, Mingxue、Lv, Pin
- 首页署名机构 中科院自动化所、北京邮电大学
- 机构优先级 A2 · 直接相关 · 动态检索、版本关系
- 依据为 13 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

让检索系统追踪来源的更新、删除和恢复。

## 2. 方法与实验设计

原文留作证据，另建演化日志，在检索和生成时按问题组合版本信息。第6–7页用 HoH 和 VersionQA 区分旧文干扰及多种更新操作。

## 3. 论文结论

HoH 上 Matched Vanilla 的 F1 为52.70，作者报告 EvoLog 高22.43点。该差值以匹配的普通检索为参照。

## 4. 可能影响

可把长期记忆的证据与有效期分开维护。

## 5. 批判性思考与复现建议

相较直接重建索引，增量日志依赖版本关系可靠。随机漏记更新边，对比当前问题和历史时点问题的错误率。

## 6. 证据可信度 3/5

操作前后检查能定位失效阶段。沿日志扩展也会引入额外证据，需等上下文预算验证。
