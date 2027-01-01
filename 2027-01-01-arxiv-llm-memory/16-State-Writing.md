# Verified and Learned State Writing for Few-Step Flow-Map Language Models

[arXiv](https://arxiv.org/abs/2612.49495) · [官方 PDF](https://arxiv.org/pdf/2612.49495) · [本地 PDF](sources/2612.49495.pdf) · [日报](README.md)

- v1 提交于 2026-12-30（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Li, Zhiqi、Zhu, Yuchen、Peng, Fred Zhangzhi、Chen, Duowen、Tao, Molei、Zhu, Bo
- 首页署名机构 Georgia Tech、Duke
- A2 · 弱相关但具启发性 · 生成状态、并行解码

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

让并行草稿分支根据已选前缀改变后续分布。

## 方法与实验

将父节点前缀写入草稿状态，比较额外调用但不写入的控制组。第5–6页分别研究推测验证和按奖励选择写入位置。

## 论文结论

困难数独四次调用下准确率从调优采样器的71.8%升至82.2%，直接训练输出端为68.8%。

## 可能影响

可检验中间状态写入对生成一致性的作用。

## 批判性思考与复现建议

相比独立位置预测，错误写入也可能放大早期偏差。固定调用量注入错误前缀，测分支恢复率。

## 证据可信度 3/5

写入与额外计算有对照。数独结构明确，无法直接推断开放文本或长期记忆收益。
