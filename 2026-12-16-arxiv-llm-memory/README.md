# 2026-12-16 arXiv LLM Memory 日报

已完成 20 篇中文评析、20 份官方 PDF。仅覆盖官方 Wednesday, 16 December 2026 批次的 New submissions：cs 960 篇，stat.ML 17 篇，共 977 个唯一新投稿。北京时间 2026-12-16 17:20 后核验；冬令时公告通常对应美东前日 20:00、北京时间当日 09:00。首次提交日期单独列于笔记，不能替代公告日期。

来源：[cs new](https://arxiv.org/list/cs/new)、[stat.ML new](https://arxiv.org/list/stat.ML/new)。本地 sources 保存列表快照、摘要页与全文文本；仓库的 new-submissions.tsv、selection-audit.json 和 verification.json 保存必要清单。没有混入 cross-list 或 replacement。

## 排序与筛选

先按机构优先级，再按直接相关性、方法新意和证据排序。P1 包含优先工业机构、顶尖研究大学及联合团队；P2 为研究机构补充。同层不人为制造精确校名排名。全批标题/摘要初筛，30 篇候选下载全文，最终按首页署名与正文选择 20 篇；未声称核验了全部 977 篇机构。FFM、ENGRAM 标注弱相关但具启发性，具身与 RTL 工作标注相关扩展。

|排名|论文与中文笔记|机构|标签|可信度|PDF|
|---|---|---|---|---|---|
|1|[MemForage](01-MemForage.md)|Alibaba 淘宝天猫；浙江大学；杭州电子科技大学|P1 优先机构；直接相关；agent memory；RL retrieval|4/5|[PDF](papers/2612.23512.pdf)|
|2|[Hinge](02-Hinge.md)|Alibaba；中国科学院深圳先进技术研究院；中国科学院大学；清华大学；上海交通大学|P1 优先机构；直接相关；context compaction；agent RL|4/5|[PDF](papers/2612.23859.pdf)|
|3|[SoloSpec](03-SoloSpec.md)|NVIDIA|P1 优先机构；直接相关；diffusion LLM；self-speculation|4/5|[PDF](papers/2612.23239.pdf)|
|4|[Compute-Commit-Retrieve](04-Compute-Commit-Retrieve.md)|Princeton University|P1 优先机构；直接相关；latent memory；causal analysis|4/5|[PDF](papers/2612.23920.pdf)|
|5|[SkillRefiner](05-SkillRefiner.md)|UT Austin；OpenHands；New York University；Carnegie Mellon University|P1 优先机构；直接相关；procedural memory；offline skill learning|4/5|[PDF](papers/2612.22969.pdf)|
|6|[DiME](06-DiME.md)|AstraZeneca；Oxford；UCL；Cambridge；Edinburgh；Pathos AI|P1 优先机构；直接相关；scientific agent memory；continual improvement|4/5|[PDF](papers/2612.24873.pdf)|
|7|[CertMem](07-CertMem.md)|浙江大学；Nanyang Technological University；香港理工大学|P1 优先机构；直接相关；conflict resolution；deletion；reliable memory|4/5|[PDF](papers/2612.24625.pdf)|
|8|[AnchorOpt](08-AnchorOpt.md)|IBM Research；MIT|P1 优先机构；直接相关；agent memory；harness optimization|3/5|[PDF](papers/2612.25069.pdf)|
|9|[SAADI](09-SAADI.md)|EPFL；HSLU|P1 优先机构；直接相关；retrieval memory；document state|4/5|[PDF](papers/2612.23014.pdf)|
|10|[Carry-Looped-Diffusion](10-Carry-Looped-Diffusion.md)|Helmholtz AI；Technical University of Munich；Munich Center for Machine Learning|P1 优先机构；直接相关；diffusion LLM；latent state carry|4/5|[PDF](papers/2612.24815.pdf)|
|11|[Note-to-Self](11-Note-to-Self.md)|Hippocratic AI；Carnegie Mellon University|P1 优先机构；直接相关；conversational memory；speech personalization|4/5|[PDF](papers/2612.23471.pdf)|
|12|[Tacit](12-Tacit.md)|Xiaohongshu；Georgia Institute of Technology|P1 优先机构；直接相关；latent memory；document internalization|4/5|[PDF](papers/2612.23880.pdf)|
|13|[T2-Cache](13-T2-Cache.md)|Beihang University；Xiaohongshu|P1 优先机构；直接相关；procedural memory；risk-aware selection|4/5|[PDF](papers/2612.24730.pdf)|
|14|[QueEn](14-QueEn.md)|Seoul National University|P1 优先机构；直接相关；KV memory；long reasoning|4/5|[PDF](papers/2612.23010.pdf)|
|15|[RoboRSIBench](15-RoboRSIBench.md)|上海交通大学；上海人工智能实验室；浙江大学；NUS；深圳大学；UNC Chapel Hill|P1 优先机构；相关扩展；self-evolving memory；embodied benchmark|3/5|[PDF](papers/2612.25122.pdf)|
|16|[AMiND](16-AMiND.md)|Adelaide University；A*STAR；CAS；Monash；SUSTech；UNSW；Metacognition；Spatialtemporal AI|P1 优先机构；相关扩展；agentic KV memory；robotics|3/5|[PDF](papers/2612.24836.pdf)|
|17|[VeriMA](17-VeriMA.md)|Singapore Management University；A*STAR|P1 优先机构；相关扩展；working/procedural memory；RTL agents|3/5|[PDF](papers/2612.23601.pdf)|
|18|[Factorized-Fast-Memories](18-Factorized-Fast-Memories.md)|Peking University；Northwestern Polytechnical University；TapTap；Hefei University of Technology|P1 优先机构；弱相关但具启发性；fast weights；associative memory|3/5|[PDF](papers/2612.23861.pdf)|
|19|[ENGRAM](19-ENGRAM.md)|Khalifa University；MBZUAI；Monash；Aalto/ELLIS；UBC/Vector；Aarhus；UNSW（署名见 PDF）|P1 优先机构；弱相关但具启发性；continual learning；associative recall|4/5|[PDF](papers/2612.24945.pdf)|
|20|[SpillKV](20-SpillKV.md)|Xi’an Jiaotong University；Shanghai Innovation Institute|P2 研究机构补充；直接相关；hybrid memory；retrieval recovery|3/5|[PDF](papers/2612.24831.pdf)|

## 机构分布

按论文计数，联合署名可重叠：Alibaba 2，NVIDIA 1，IBM Research/MIT 1，Princeton 1，EPFL 1，CMU 参与 2，Xiaohongshu 参与 2，浙江大学参与 3。另有 Oxford/UCL/Cambridge 联合生物研究、TUM/Helmholtz、SNU、北大等团队。P1 19 篇、P2 1 篇。机构核验以 PDF 首页为准；可信度独立于机构等级。

## 主题趋势

- 记忆使用由相关性转向下游价值：MemForage 学多步取证，T2-Cache 估计收益与伤害，AnchorOpt 优化运行时访问。
- 生命周期与冲突语义：CertMem 处理依赖失效、删除与不确定排序，VeriMA 区分调试局部经验和跨任务知识。
- 参数化、递归与 KV 记忆连接：Tacit 编译到适配器，Princeton 追踪递归到 KV 的因果写入，SpillKV 用外部恢复补偿内部遗忘。常数 GPU 状态并非常数总存储。
- Diffusion 跨步状态复用：SoloSpec 共享底座与缓存，Carry-Looped-Diffusion 结合两类 carry；应按端到端计算预算比较。
- 经验迁移评估：SkillRefiner 利用延迟反馈，DiME 学方法论，RoboRSIBench 隔离练习与考试。反复访问同题的提升与未见任务泛化必须分开。

## 最值得深读的 3 篇

1. **MemForage**：直接对应长对话记忆，可复现索引、动作与奖励；重点检查同预算收益及强制搜索偏差。
2. **Tacit**：适合 latent/参数化记忆，forward-only 部署与 binding/protection 指标值得借鉴；相对 ICL 仍有质量损失。
3. **CertMem**：适合个性化记忆更新与冲突研究；形式保证清晰，但自然语言抽取错误仍是关键边界。

推荐依据研究价值，不代表已独立复现实验。所有数值来自作者报告；每篇将直接证据与推断分开。

## 交付核验

20 份 PDF 通过文件头和逐页解析检查，共 502 页；大小、SHA-256、页数、提交日期见 verification.json。所有笔记有六个要求章节，笔记和 README 的本地 PDF 相对链接已检查。阅读覆盖方法、实验及关键局限，未声称逐字精读全部附录或独立运行代码。
