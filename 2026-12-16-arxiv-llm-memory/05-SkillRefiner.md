# 05. SkillRefiner: Offline Skill Refinement from Historical Agent Traces

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.22969v1)；[官方 PDF](https://arxiv.org/pdf/2612.22969v1)；[仓库 PDF](papers/2612.22969.pdf)
- 首次提交日期：2026-09-30。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Khatry, Anirudh、Smith, Calvin、Durrett, Greg、Dillig, Isil、Neubig, Graham。
- 机构：UT Austin；OpenHands；New York University；Carnegie Mellon University。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：直接相关；procedural memory；offline skill learning。
- 阅读证据：可访问完整官方 PDF，共 47 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**从历史成功与失败轨迹的重复模式中离线修订技能文本，减少候选技能反复在线运行的需求。

## 2. 怎么做、实验如何设计

**论文证据：**对轨迹摘要嵌入聚类，结合延迟反馈提出有针对性的技能修改。使用 OpenHands harness、两种能力不同的模型，评估 SpreadsheetBench、DAPO-Math 和生产 PR review；PR 数据为 639 条修订、145 条评估。对比初始技能、Trace2Skill、可运行场景下的 GEPA，采用配对 bootstrap。

## 3. 结论

**论文证据与适用边界：**表 1 中 GPT-5.4-mini 的 LLM 初始表格技能从 77.5% 到 84.0%；较强人工技能从 86.0% 到 86.5%，显示提升空间差异。PR review F1 的绝对值仍低。

## 4. 未来影响

**评析/推断：**适用于不可回放环境或反馈延迟的经验库改进，可作为自演化记忆的离线更新阶段。

## 5. Critical thinking

**评析与复现建议：**开发者最终修改仅是有用建议的代理标签，未采纳不一定错误；历史日志也受既有策略选择偏差影响。技能收益不能归因于单条记忆。建议按时间/仓库切分，人工核查 PR 标签，匹配修订 token 预算，并测试新增技能造成的旧任务退化。

## 6. 可信度判断

**4/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。证据覆盖较充分，但缺少本次独立复现，结果仍是作者报告。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
