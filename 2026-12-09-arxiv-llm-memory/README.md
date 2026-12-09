# 2026-12-09 arXiv LLM Memory：20篇中文评析与官方PDF

本日交付：20篇中文六项评析、20份有效官方PDF、逐篇作者/机构/日期记录、SHA-256清单。原先“未完成”的进度说明原文保留在 [历史进度](progress-before-completion.md)，本文件为本日增量完成后的结果。

## 正式批次与筛选边界

官方列表为 **Wednesday, 9 December 2026**，对应北京时间12月9日、美国东部12月8日晚间公告。只取 **New submissions**：cs 963篇、stat.ML 14篇，共977个唯一ID；排除Cross-lists、Replacements。不把提交日期当作公告日期，不补入旧论文凑数。

来源：[cs](https://arxiv.org/list/cs/new)、[stat.ML](https://arxiv.org/list/stat.ML/new)。动态new链接会滚动；本地保存的cs.html/stat.ML.html及 [完整ID/摘要清单](new-submissions.json) 是本次批次快照。初筛58个标题关键词候选，另扩展16个长任务、检索、技能与潜状态方向候选；下载候选不等于入选。最终所有20个ID均回查977个New submissions集合。

优先级A：已核验的强工业研究团队/研究型高校参与；同层先直接相关，再方法新颖性、严谨性和潜在影响。A层内不以企业品牌强行压过直接相关高校工作。C层：机构未核验的启发性补充。19篇A层、1篇C层。3篇明确标注弱相关但具启发性（RoboKata、LatentShield、Bicameral）；FlashMem因可恢复证据与KV复用的组合设计作为唯一机构未核验补充。机构排序不是可信度分数。

## 入选名单

| 排名 | 论文与中文评析 | 机构 | 相关方向 | 可信度 |
|---|---|---|---|---|
| 1 | [Context-Bookmarking](01-Context-Bookmarking.md) · [PDF](pdfs/2612.12493.pdf) | Amazon | agent memory；可恢复上下文压缩 | 4/5 |
| 2 | [SOMem](02-SOMem.md) · [PDF](pdfs/2612.12580.pdf) | 复旦大学；Baidu；中国人民大学；清华大学 | 记忆维护；版本；自演化 | 4/5 |
| 3 | [Delta-Rule-Capacity](03-Delta-Rule-Capacity.md) · [PDF](pdfs/2612.13272.pdf) | 复旦大学；中国人民大学 | latent memory；delta rule；记忆编辑与干扰 | 4/5 |
| 4 | [CarryKV](04-CarryKV.md) · [PDF](pdfs/2612.12618.pdf) | Korea University | latent memory；KV；关系绑定 | 4/5 |
| 5 | [Write-Path-Leak](05-Write-Path-Leak.md) · [PDF](pdfs/2612.12108.pdf) | University of British Columbia Okanagan；独立研究者 | 共享记忆；写入安全；多用户隔离 | 4/5 |
| 6 | [Source-Revocation](06-Source-Revocation.md) · [PDF](pdfs/2612.12564.pdf) | Sofia University；Indiana University；UC San Diego；Northeastern University；Michigan State University | 来源撤销；记忆失效；RAG | 4/5 |
| 7 | [AgentBlackBox](07-AgentBlackBox.md) · [PDF](pdfs/2612.13437.pdf) | Rochester Institute of Technology；NVIDIA | 反事实经验；修复选择；世界模型 | 4/5 |
| 8 | [Agentic-Grep](08-Agentic-Grep.md) · [PDF](pdfs/2612.13150.pdf) | Carnegie Mellon University；Bosch Research North America | 检索记忆；上下文去重；工具轨迹 | 4/5 |
| 9 | [VideoFS](09-VideoFS.md) · [PDF](pdfs/2612.12509.pdf) | 中国科学技术大学；中国科学院自动化研究所；Metastone Technology | 多模态检索记忆；源证据回查 | 4/5 |
| 10 | [SAVE](10-SAVE.md) · [PDF](pdfs/2612.12824.pdf) | 华中科技大学；Singapore Management University；中国人民大学 | personalization；主动助手；多目标成本权衡 | 4/5 |
| 11 | [Forth-and-Back](11-Forth-and-Back.md) · [PDF](pdfs/2612.12383.pdf) | University of Georgia；Georgia Institute of Technology | 失败记忆；技能修复；自演化 | 3/5 |
| 12 | [LEAF](12-LEAF.md) · [PDF](pdfs/2612.12514.pdf) | 东华大学；复旦大学 | 经验学习；失败归因 | 3/5 |
| 13 | [Corrected-Fisher](13-Corrected-Fisher.md) · [PDF](pdfs/2612.12939.pdf) | Seoul National University | latent memory；linear attention；state pruning | 4/5 |
| 14 | [MADE](14-MADE.md) · [PDF](pdfs/2612.12621.pdf) | 武汉大学；中关村学院；华东师范大学；中山大学 | 记忆审计；多目标；检索选择 | 3/5 |
| 15 | [ASGM](15-ASGM.md) · [PDF](pdfs/2612.12732.pdf) | 香港中文大学；LMU Munich；电子科技大学；Personal World Labs；MCML；Technical University of Munich | 演化记忆；多智能体组织 | 3/5 |
| 16 | [dLLMSlice](16-dLLMSlice.md) · [PDF](pdfs/2612.13541.pdf) | Virginia Tech | diffusion LLM；KV调度 | 3/5 |
| 17 | [RoboKata](17-RoboKata.md) · [PDF](pdfs/2612.11911.pdf) | National University of Singapore；复旦大学；上海交通大学 | in-context learning；具身示范记忆；弱相关但具启发性 | 4/5 |
| 18 | [LatentShield](18-LatentShield.md) · [PDF](pdfs/2612.12681.pdf) | University of Maryland；All Purpose AI | 弱相关但具启发性；latent通信；状态审计 | 3/5 |
| 19 | [Bicameral](19-Bicameral.md) · [PDF](pdfs/2612.12167.pdf) | University of Washington | 弱相关但具启发性；latent参数表示；内存效率 | 3/5 |
| 20 | [FlashMem](20-FlashMem.md) · [PDF](pdfs/2612.11982.pdf) | PDF首页标识 KVCache.AI、MADSys；具体大学/企业归属未核验 | agent memory；检索；KV复用 | 4/5 |

## 当天最值得深读的3篇

1. **SOMem**：把schema维护与事实版本联合建模，直接回应长期记忆自污染。值得拆开版本状态、维护策略与RL训练三种贡献；百万token下仅领先0.39点，不能忽略规模衰减。
2. **Delta-Rule-Capacity**：把“旧事实没改为何忘了”写成可控反事实实验和容量命题。最有启发的是旧值进入写入向量的接口；Exact-Diff的外部旧值预算与定理正间隔条件是必读限制。
3. **Context-Bookmarking**：在实际长任务中把压缩与可精确恢复接口结合，方法易实现、对照明确。适合作为工程基线，但Pro仅领先0.1点且并非所有任务成本最优。

补充：关注多目标记忆使用时优先读 **MADE**。它有多维目标、记忆包方向干预、成本约束与反向暴露指标；当前测的是价值表达，不应称作通用多目标任务效用benchmark。

## 机构分布

按论文计数，跨机构合作重复计数；这是署名分布，不是机构排名。FlashMem的KVCache.AI/MADSys仅有标识，未映射为具体大学或企业。


| 核验机构/署名 | 入选篇数 |
|---|---|
| Fudan University | 4 |
| Renmin University of China | 3 |
| Amazon | 1 |
| Baidu | 1 |
| 清华大学 | 1 |
| Korea University | 1 |
| University of British Columbia Okanagan | 1 |
| 独立研究者 | 1 |
| Sofia University | 1 |
| Indiana University | 1 |
| UC San Diego | 1 |
| Northeastern University | 1 |
| Michigan State University | 1 |
| Rochester Institute of Technology | 1 |
| NVIDIA | 1 |
| Carnegie Mellon University | 1 |
| Bosch Research North America | 1 |
| 中国科学技术大学 | 1 |
| 中国科学院自动化研究所 | 1 |
| Metastone Technology | 1 |
| 华中科技大学 | 1 |
| Singapore Management University | 1 |
| University of Georgia | 1 |
| Georgia Institute of Technology | 1 |
| 东华大学 | 1 |
| Seoul National University | 1 |
| 武汉大学 | 1 |
| 中关村学院 | 1 |
| 华东师范大学 | 1 |
| 中山大学 | 1 |
| 香港中文大学 | 1 |
| LMU Munich | 1 |
| 电子科技大学 | 1 |
| Personal World Labs | 1 |
| MCML | 1 |
| Technical University of Munich | 1 |
| Virginia Tech | 1 |
| National University of Singapore | 1 |
| 上海交通大学 | 1 |
| University of Maryland | 1 |
| All Purpose AI | 1 |
| University of Washington | 1 |

## 主题趋势与研究判断

- **写入、修改与撤销比静态召回更受关注**：SOMem、Delta-Rule、Write-Path-Leak、Source-Revocation分别研究有效性维护、状态干扰、跨用户污染和来源失效。
- **保留源证据和可恢复接口**：Context-Bookmarking、VideoFS、FlashMem避免让压缩摘要成为唯一证据；需要同时报告回读成本、定位失败与缓存一致性。
- **经验记忆进入修复与组织演化**：Forth-and-Back、LEAF、AgentBlackBox和ASGM把失败轨迹转成技能或团队修改；必须区分在线测试反馈、选择集分数与独立泛化。
- **latent memory的内容与系统成本要分开**：CarryKV和Corrected-Fisher测关系/检索保留；dLLMSlice、Bicameral分别改善扩散推理调度与参数内存效率，后者不构成长期语义记忆证据。
- **个性化不只有答对**：SAVE显式计入打扰成本，MADE揭示非目标维度变化。推断：未来应联合报告正确率、更新稳定性、多目标冲突、用户负担与推理成本。

以上趋势只描述本日入选集，不代表全领域论文频率或已证实的长期方向。

## 阅读与交付核验

全部入选PDF已下载并验证PDF头、EOF、双解析器页数及全页文本可读；首页已渲染核验署名。阅读重点为方法、实验、结果与局限，逐篇写明证据覆盖；没有独立跑代码，也不声称逐页复核所有附录证明。3/5与4/5评分依据对照、实验范围和可复现条件，未因机构好直接加分。

[机器可读交付清单](selected-papers.json) 包括PDF页数、字节数、SHA-256、作者、v1日期与相对路径；[候选筛选记录](screening.md)说明入选与未入选边界。未完成或无效的候选PDF不进入交付仓库。仓库中的本地PDF链接全部指向pdfs/内实际文件。
