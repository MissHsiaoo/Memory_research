# LDIS: Efficient Long-Context Training Data Synthesis via Interleaved Study

[arXiv](https://arxiv.org/abs/2612.49969) · [官方 PDF](https://arxiv.org/pdf/2612.49969) · [本地 PDF](sources/2612.49969.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Lu, Miao、Yu, Zhiding、Blanchet, Jose、Villa, Oreste、Fu, Yaosheng
- 首页署名机构 NVIDIA Research、Stanford
- A1 · 弱相关但具启发性 · 长上下文训练、信息保留

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

在文档多个位置训练模型回忆前文。

## 方法与实验

教师从增长的前缀生成问答并穿插回原文，分别归一化原文和答案损失。第6、9页对照64K与256K训练。

## 论文结论

图1中匹配词元预算后，64K 的 Qwen3.5-4B-SWA-2FA 五项均分从34.9升至42.9，256K 同配置从32.0升至34.2。

## 可能影响

可为有限容量循环状态提供分散的保留监督。

## 批判性思考与复现建议

相比末尾集中提问，穿插位置也改变了局部预测难度。固定问答内容随机移动位置，按证据距离分析。

## 证据可信度 4/5

有多架构与损失消融。教师生成成本及合成问答风格可能限制迁移。
