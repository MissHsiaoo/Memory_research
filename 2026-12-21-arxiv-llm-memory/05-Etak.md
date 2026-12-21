# Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness

[arXiv](https://arxiv.org/abs/2612.30218) · [官方 PDF](https://arxiv.org/pdf/2612.30218) · [本地 PDF](sources/2612.30218.pdf) · [日报](README.md)

- 首次提交 2026-12-18（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Yan, Yuxuan、Jiang, Shiqi、Chen, Siru、Ma, Ruichun、Yang, Yifan、Ding, Xin、Cao, Ting、Yang, Qianqian、Shi, Zhiguo、Shu, Yuanchao
- 首页署名机构 Microsoft Research、浙江大学、中国科学技术大学、清华大学
- 机构优先级 A1 · 直接相关 · 具身智能体、联想记忆
- 依据为 17 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

让导航智能体在执行中积累可用于后续决策的环境关系。

## 2. 方法与实验设计

第4页展示联想记忆、视觉语言推理器、局部导航执行器与多级验证器。用 HM3D-OVON、A-EQA 及自建 MMI-Nav 比较15个方法。

## 3. 论文结论

相对各自最强基线，作者报告 HM3D-OVON 成功率提升25个百分点，A-EQA 的 LLM-Match 提升24.2个百分点。

## 4. 可能影响

长期助手也可保留目标、证据与执行反馈的关联。

## 5. 批判性思考与复现建议

比静态地图多了持续校验，但收益可能来自额外推理。固定视觉调用预算，分别移除联想边和验证器，在物体搬移后测纠错步数。

## 6. 证据可信度 3/5

跨任务结果支持整套系统。新基准与模型裁判限制了对记忆单模块的归因。
