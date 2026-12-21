# Early Memories Don't Fade Easily: On the Difficulty of Unlearning Pretraining Knowledge

[arXiv](https://arxiv.org/abs/2612.29954) · [官方 PDF](https://arxiv.org/pdf/2612.29954) · [本地 PDF](sources/2612.29954.pdf) · [日报](README.md)

- 首次提交 2026-12-18（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Boroojeny, Ali Ebrahimpour、Wang, Yian、Chandrasekaran, Varun
- 首页署名机构 UIUC
- 机构优先级 A2 · 直接相关 · 参数记忆、遗忘
- 依据为 35 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

检验相同知识在预训练不同阶段写入后是否同样容易删除。

## 2. 方法与实验设计

从头训练并改变遗忘集进入时点，匹配删除前困惑度，再以固定预算比较多种遗忘方法及后期微调对照。

## 3. 论文结论

第9页表1显示，即使初始拟合接近，较早进入并维持更久的知识通常更难移除。

## 4. 可能影响

遗忘基准应记录接触时点与持续时间。

## 5. 批判性思考与复现建议

仅用微调植入知识可能高估删除效果。固定总曝光次数，交叉改变首次出现和最后复习时点，再检查改写问题的残留。

## 6. 证据可信度 4/5

控制训练历史强化了解释力。第10页的单调性证明仅覆盖简化双层线性模型。
