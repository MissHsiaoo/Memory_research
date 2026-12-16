# 16. Mind the Cache: Agentic KV Memory Control for World Action Models

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.24836v1)；[官方 PDF](https://arxiv.org/pdf/2612.24836v1)；[仓库 PDF](papers/2612.24836.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Wang, Junyan、Liu, Zheyuan、Miao, Bo、Ji, Kangyi、Chen, Qi、Bai, Yang、Hu, Bingzhang、Zhang, Xinyu、Zheng, Feng、Hengel, Anton van den、Gong, Dong。
- 机构：Adelaide University；A*STAR；CAS；Monash；SUSTech；UNSW；Metacognition；Spatialtemporal AI。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：相关扩展；agentic KV memory；robotics。
- 阅读证据：可访问完整官方 PDF，共 22 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**让视觉语言代理将任务进度、关键帧和区域标记直接写入世界动作模型的原生 KV，连接显式记忆与动作执行。

## 2. 怎么做、实验如何设计

**论文证据：**Fast-WAM 的视频专家冻结，动作专家按任务微调；Qwen3.8-27B 维护文本长期状态，单动作块读取工作记忆。每任务 50 演示中 45 训练、5 验证，另有脚本数据；RMBench 九任务每题 100 测试场景，另测 RoboTwin-MeM，含模块消融。

## 3. 结论

**论文证据与适用边界：**RMBench 平均成功率 95.8%，RoboTwin-MeM 92.1%。表中多数其他方法结果来自既有论文；95.8 对 94.0 的最强基线差距应结合协议与方差理解。

## 4. 未来影响

**评析/推断：**记忆不必只以自然语言提示进入执行器；对控制任务，原生缓存接口可能提供更直接的条件通路。

## 5. Critical thinking

**评析与复现建议：**系统同时包含代理、检测器、微调及额外脚本数据，不能把全部增益归因于 KV 写入。按任务训练不等于开放世界迁移。建议统一数据量和计算预算重跑最强基线，测错误进度判断、丢帧和任务切换下的记忆恢复。

## 6. 可信度判断

**3/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。结论受到样本、对照公平性或适用范围的明显限制，宜先复现关键消融再用于系统设计。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
