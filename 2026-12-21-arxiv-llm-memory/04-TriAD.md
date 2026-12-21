# TriAD: A Tri-Mode Autoregressive-Diffusion Language Model

[arXiv](https://arxiv.org/abs/2612.29567) · [官方 PDF](https://arxiv.org/pdf/2612.29567) · [本地 PDF](sources/2612.29567.pdf) · [日报](README.md)

- 首次提交 2026-12-17（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Liu, Yong、Jung, Yeonjoon、Wu, Xiaoyou、Lou, Yuxuan、Hoang, Scott、Jaiswal, Ajay、Ilhan, Faith、Kim, Han-byul、Hannah, Lauren、Dixit, Richa、Cho, Minsik、Hsieh, Cho-Jui、Lin, Yingyan Celine
- 首页署名机构 Apple、Georgia Tech、NUS、UCLA
- 机构优先级 A1 · 直接相关 · 扩散语言模型、自推测解码
- 依据为 18 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

让同一骨干支持自回归、独立扩散和自推测三种生成方式。

## 2. 方法与实验设计

冻结原模型，训练可切换低秩适配器和归一化参数。草稿使用最后16层并跳过一半前馈模块，完整36层自回归模型验证。分别测八项质量与七项解码任务。

## 3. 论文结论

第9页表1对应的独立扩散均分为 70.7，对照为 69.9。单张 H200、批量1 的自推测解码阶段平均加速 5.47 倍。

## 4. 可能影响

同一部署可以按负载切换解码策略。

## 5. 批判性思考与复现建议

相较外置草稿模型，共享权重能减少副本，但长提示可能使预填充主导总时间。固定输出长度并扫描批量，记录首字延迟、吞吐和接受长度。

## 6. 证据可信度 4/5

拆开了质量和速度测试，且有其他推测方法对照。两项数字来自不同模式，不能合成一个性能点。
