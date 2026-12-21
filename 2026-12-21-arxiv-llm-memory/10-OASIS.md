# Learning from What Users Do Not Say: Self-Evolving Assistants by Internalizing Latent Thoughts

[arXiv](https://arxiv.org/abs/2612.30186) · [官方 PDF](https://arxiv.org/pdf/2612.30186) · [本地 PDF](sources/2612.30186.pdf) · [日报](README.md)

- 首次提交 2026-12-18（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Chen, Jiawei、Pan, Ruotong、Cao, Boxi、Zhang, Yunfei、Kong, Lingdi、Ou, Wenwu、Han, Xianpei、Sun, Le、Wu, Xiangyu、Lin, Hongyu
- 首页署名机构 中科院软件所、国科大、快手
- 机构优先级 A2 · 直接相关 · 个性化、隐含意图、自蒸馏
- 依据为 18 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

训练助手理解对话中没有明说的需求。

## 2. 方法与实验设计

模拟器提供隐藏想法用于冷启动，同一模型再从可见隐状态的视角向仅见对话的视角蒸馏。用两种 Qwen3 规模、开放任务和商业客服测试。

## 3. 论文结论

第6页表1中，8B 在两位裁判下的 WildBench 总分从只做监督训练的24.71和45.53升至37.66和54.67。

## 4. 可能影响

可为个性化助手提供训练信号，部署时无需访问用户的隐含想法。

## 5. 批判性思考与复现建议

区别于直接拼接用户画像，模型把规律写入参数。模拟偏差可能让助手过度推断。用相同话语配不同真实意图，比较主动澄清率和误判率。

## 6. 证据可信度 3/5

双裁判和阶段对照有信息量。第10页承认模拟想法只是代理，分数无法证明准确读出个人心理。
