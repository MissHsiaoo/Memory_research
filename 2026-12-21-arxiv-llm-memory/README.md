# 2026-12-21 · LLM 记忆与扩散语言模型

[cs 新稿](https://arxiv.org/list/cs/new) 886 条，[stat.ML 新稿](https://arxiv.org/list/stat.ML/new) 10 条。北京时间 12 月 21 日 15:20 核验，两页均标注 Monday, 21 December 2026。美东 12 月 20 日 20:00 对应北京时间 21 日 09:00。仅取 New submissions，排除交叉与替换稿，按编号去重后 896 条。初筛标题与摘要关键词，提取 32 份候选原文，逐篇核对入选论文的首页和正文，选入 20 篇。Baton 与 EvoLog 的 v1 提交于 11 月 5 日，按首次公告归入本批。[新稿编号与标题](batch.tsv) · [原文校验清单](papers.tsv)

## 最值得深读的三篇

1. [MemRetain](01-MemRetain.md) 让同一问题在多轮写入后反复接受测试，可定位记忆从哪一轮开始失效。适合作为写入器消融的起点。
2. [腾讯的版本记忆](02-Versioned-Memory.md) 给出保留旧称却不推荐旧账号的线上案例。与第一篇对照时，尤其要区分应当保留的事实和应当失效的建议。
3. [日期互换检验](06-Date-Swap.md) 固定证据后交换日期，揭示普通问答分数上升仍可能掩盖时间方向判断失败。复现实验成本较低。

## 机构与主题

按最高优先级署名计，指定企业参与 5 篇（Microsoft Research 2 篇，Alibaba、Tencent、Apple 各 1 篇），其他重点高校或研究机构 12 篇，另选 3 篇黑马。跨机构不重复计数。A1、A2 分别对应前两组，B 为较低机构优先级补充。组内先考虑与研究问题的直接关联，再看方法新意、对照与潜在影响。可信度单列。

本组同时出现写入保留、版本有效性和读取决策三类问题。建议把同一条用户偏好依次设为新增、替换、撤销，再用新旧说法分别追问，分开统计历史召回、当前值准确率和过期误用。三篇扩散工作则分别改变填充次序、草稿生成方式和编码器刷新频率，比较时需拆开单次质量、重复采样成本与端到端延迟。

## 按优先级排列的论文

|序|评析|署名机构（节选）|层级与关联|方向|可信度|原文|
|---|---|---|---|---|---|---|
|1|[MemRetain](01-MemRetain.md)|Alibaba|A1 · 直接相关|长期记忆、强化学习|4/5|[arXiv](https://arxiv.org/abs/2612.30181) · [PDF](sources/2612.30181.pdf)|
|2|[Versioned-Memory](02-Versioned-Memory.md)|Tencent|A1 · 直接相关|版本记忆、个性化客服|4/5|[arXiv](https://arxiv.org/abs/2612.30884) · [PDF](sources/2612.30884.pdf)|
|3|[OSE](03-OSE.md)|Microsoft Research|A1 · 直接相关|扩散语言模型、采样|4/5|[arXiv](https://arxiv.org/abs/2612.30508) · [PDF](sources/2612.30508.pdf)|
|4|[TriAD](04-TriAD.md)|Apple|A1 · 直接相关|扩散语言模型、自推测解码|4/5|[arXiv](https://arxiv.org/abs/2612.29567) · [PDF](sources/2612.29567.pdf)|
|5|[Etak](05-Etak.md)|Microsoft Research|A1 · 直接相关|具身智能体、联想记忆|3/5|[arXiv](https://arxiv.org/abs/2612.30218) · [PDF](sources/2612.30218.pdf)|
|6|[Date-Swap](06-Date-Swap.md)|香港中文大学|A2 · 直接相关|对话记忆、时间冲突|4/5|[arXiv](https://arxiv.org/abs/2612.30091) · [PDF](sources/2612.30091.pdf)|
|7|[DynaCAST](07-DynaCAST.md)|南开大学|A2 · 直接相关|潜在状态、长程智能体|4/5|[arXiv](https://arxiv.org/abs/2612.30799) · [PDF](sources/2612.30799.pdf)|
|8|[SafeDarwin](08-SafeDarwin.md)|浙江大学|A2 · 直接相关|自演化记忆、安全校准|3/5|[arXiv](https://arxiv.org/abs/2612.29966) · [PDF](sources/2612.29966.pdf)|
|9|[OPCR](09-OPCR.md)|中科院自动化所|A2 · 直接相关|记忆安全、使用策略|3/5|[arXiv](https://arxiv.org/abs/2612.30670) · [PDF](sources/2612.30670.pdf)|
|10|[OASIS](10-OASIS.md)|中科院软件所|A2 · 直接相关|个性化、隐含意图、自蒸馏|3/5|[arXiv](https://arxiv.org/abs/2612.30186) · [PDF](sources/2612.30186.pdf)|
|11|[IMPRINT](11-IMPRINT.md)|中国人民大学|A2 · 直接相关|长期对话、稀疏检索|4/5|[arXiv](https://arxiv.org/abs/2612.30095) · [PDF](sources/2612.30095.pdf)|
|12|[Preference-Completion](12-Preference-Completion.md)|中关村学院|A2 · 直接相关|个性化生成、偏好分布|3/5|[arXiv](https://arxiv.org/abs/2612.30034) · [PDF](sources/2612.30034.pdf)|
|13|[EvoLog](13-EvoLog.md)|中科院自动化所|A2 · 直接相关|动态检索、版本关系|3/5|[arXiv](https://arxiv.org/abs/2612.30707) · [PDF](sources/2612.30707.pdf)|
|14|[Baton](14-Baton.md)|香港科技大学|A2 · 直接相关|潜在记忆、跨模型缓存|4/5|[arXiv](https://arxiv.org/abs/2612.30710) · [PDF](sources/2612.30710.pdf)|
|15|[Early-Memories](15-Early-Memories.md)|UIUC|A2 · 直接相关|参数记忆、遗忘|4/5|[arXiv](https://arxiv.org/abs/2612.29954) · [PDF](sources/2612.29954.pdf)|
|16|[GateTree](16-GateTree.md)|中科院数学与系统科学研究院|A2 · 弱相关但具启发性|多智能体、上下文共享|4/5|[arXiv](https://arxiv.org/abs/2612.30161) · [PDF](sources/2612.30161.pdf)|
|17|[LSM-VLM](17-LSM-VLM.md)|UCLA|A2 · 弱相关但具启发性|空间记忆、写入验证|3/5|[arXiv](https://arxiv.org/abs/2612.30223) · [PDF](sources/2612.30223.pdf)|
|18|[DiffAR](18-DiffAR.md)|华为基础模型部门|B 黑马/启发性补充 · 直接相关|扩散语言模型、块解码|4/5|[arXiv](https://arxiv.org/abs/2612.30417) · [PDF](sources/2612.30417.pdf)|
|19|[VJI](19-VJI.md)|北京邮电大学|B 黑马/启发性补充 · 直接相关|多用户共享、权限边界|4/5|[arXiv](https://arxiv.org/abs/2612.29983) · [PDF](sources/2612.29983.pdf)|
|20|[AffectLedger](20-AffectLedger.md)|华东师范大学|B 黑马/启发性补充 · 直接相关|情感记忆、跨会话重建|3/5|[arXiv](https://arxiv.org/abs/2612.30089) · [PDF](sources/2612.30089.pdf)|
