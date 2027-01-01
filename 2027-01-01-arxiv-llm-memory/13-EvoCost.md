# EvoCost: Cost-Effective Agents via Harness Self-Evolution

[arXiv](https://arxiv.org/abs/2612.50163) · [官方 PDF](https://arxiv.org/pdf/2612.50163) · [本地 PDF](sources/2612.50163.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Fan, Meihao、Zhang, Yuxin、Fan, Ju、Zhang, Shaolei、Song, Jie、Li, Peng、Zhang, Tieying、Chen, Jianjun、Xiang, Wu、Du, Xiaoyong
- 首页署名机构 中国人民大学、ByteDance Inc.
- A2 · 直接相关 · 自演化智能体、执行经验

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

把重复执行中的冗余操作转化为可复用的程序修改。

## 方法与实验

重建调用依赖，寻找可跳过、合并或重定向的操作，验证后保留修改。第5–6页比较四个基准和三种骨干。

## 论文结论

12组配置成本均下降，平均下降22.7%，其中10组任务表现持平或提高。

## 可能影响

可将高频经验固化为程序规则，减少反复检索。

## 批判性思考与复现建议

比重放轨迹更依赖环境稳定性。改变工具返回格式和失败率，测旧规则导致的漏检及回滚成本。

## 证据可信度 4/5

逐配置报告揭示两个性能退化情形。需要计算发现和验证规则的摊销周期。
