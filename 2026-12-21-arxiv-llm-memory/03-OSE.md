# Sample the Order, Not the Token: Test-Time Scaling for Masked Diffusion Language Models

[arXiv](https://arxiv.org/abs/2612.30508) · [官方 PDF](https://arxiv.org/pdf/2612.30508) · [本地 PDF](sources/2612.30508.pdf) · [日报](README.md)

- 首次提交 2026-12-18（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Hashemzadeh, Maryam、Huang, Jerry、Chandar, Sarath、Côté, Marc-Alexandre
- 首页署名机构 Microsoft Research、Mila、Université de Montréal、Polytechnique Montréal
- 机构优先级 A1 · 直接相关 · 扩散语言模型、采样
- 依据为 39 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

检验掩码扩散模型能否通过改变填充顺序增加有效候选。

## 2. 方法与实验设计

固定词元温度和步数，只扰动下一批解掩码位置。第4页表1先检查 Dream 在 GSM8K 上的实际顺序，再考察投票和 GRPO 训练。

## 3. 论文结论

作者报告候选多样性提高到原来的 2–5 倍，训练后 MATH500 和 Countdown 分别提升 7.6、8.5 分。

## 4. 可能影响

可把解码顺序作为独立的探索变量，减少同质化采样。

## 5. 批判性思考与复现建议

逐任务调温也可接近其投票效果。若默认顺序已足够随机，增益可能消失。固定总前向次数，按初始顺序熵分层比较调温与顺序扰动。

## 6. 证据可信度 4/5

兼有顺序诊断与下游训练实验。第10页限定了近确定性采样器的优势，最高增益不能当作均值。
