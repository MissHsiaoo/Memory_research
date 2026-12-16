# 15. RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.25122v1)；[官方 PDF](https://arxiv.org/pdf/2612.25122v1)；[仓库 PDF](papers/2612.25122.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Hu, Weiye、Chen, Baijun、Tu, Zhangzheng、Jing, Chen、Yang, Zeming、Peng, Zihuan、Chen, Zanxin、Wang, Yuhao、Zhai, Shengfang、Yang, Zihan、Zhang, Jiaheng、Ding, Mingyu、Zhang, Weinan、Yang, Xiaokang、Mu, Yao。
- 机构：上海交通大学；上海人工智能实验室；浙江大学；NUS；深圳大学；UNC Chapel Hill。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：相关扩展；self-evolving memory；embodied benchmark。
- 阅读证据：可访问完整官方 PDF，共 26 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**用隔离的练习与考试阶段，区分具身代理对单任务的反复适应与经验跨任务迁移。

## 2. 怎么做、实验如何设计

**论文证据：**30 个任务跨厨房、生物实验室、超市，按三级技能 DAG 组织。Playground 给 6000 控制步，Exam 冻结代码/技能/记忆快照、禁止重置和在线验证反馈。比较 EmbodiedEvo、RPent 的零样本、DAG Transfer 与部分目标的 Direct Practice；考试使用五个匹配保留种子，练习种子不重叠。

## 3. 结论

**论文证据与适用边界：**该协议能检验练习收益是否到达未见的更复杂任务；论文同时分析练习曲线、迁移与组合瓶颈。基准价值不等于证明代理已能普遍递归自我改进。

## 4. 未来影响

**评析/推断：**可借鉴其快照隔离、无经验回流与技能依赖结构，设计多目标记忆使用评估。

## 5. Critical thinking

**评析与复现建议：**只有两个代理，每题五种子；DAG 人工指定可能偏向某类经验组织，直接练习仅覆盖超市部分目标。建议加入扰乱 DAG、无关经验和错误技能对照，分别统计动作能力、记忆质量和规划质量，扩展真实机器人验证。

## 6. 可信度判断

**3/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。结论受到样本、对照公平性或适用范围的明显限制，宜先复现关键消融再用于系统设计。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
