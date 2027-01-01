# 2027-01-01 · LLM 记忆研究

[cs](https://arxiv.org/list/cs/new) 与 [stat.ML](https://arxiv.org/list/stat.ML/new) 的官方列表均标注 Friday, 1 January 2027。[常规公告时间](https://info.arxiv.org/help/availability.html)为美东 2026 年 12 月 31 日 20:00，对应北京时间 1 月 1 日 09:00。北京时间 1 月 1 日保存完整列表，因网络超时于 1 月 2 日完成评析。仅取 New submissions 的 803 和 12 条，去重后 815 条。编号虽以 2612 开头，仍以公告日归档。通过标题和摘要初筛，提取 35 篇候选全文，核读入选论文首页及方法、实验等重点段落。[新稿清单](batch.tsv) · [原文校验](papers.tsv)

## 优先深读

1. [PersonalOSWorld](04-PersonalOSWorld.md) 把跨会话的个性化、授权和任务完成放在同一执行环境。可先按子任务与整任务得分的差距寻找失败点。
2. [RED](05-RED.md) 固定上游证据，分别测试检索、扩展和最终选择。适合查明多跳问题的证据究竟丢在哪一步。
3. [COAT](09-COAT.md) 将质量、词元和延迟同时纳入轨迹检索优化。适合在相同搜索预算下比较不同记忆系统，再用独立任务检验前沿稳定性。

## 机构与研究趋势

A1 为指定企业参与的 3 篇，Alibaba、腾讯和 NVIDIA 各 1 篇。A2 为重点高校或研究实验室参与的 14 篇，含清华 2 篇、南洋理工 2 篇。Microsoft 与 ByteDance Inc. 仅按原署名记录。B 为较低机构优先级的 3 篇黑马，分别以适用性负例、多模态真值干预和决策翻转实验入选。每篇仅计入最高一组。组内优先直接相关，再考虑方法新意、实验与影响。评分仅反映证据。

本组选文中，记忆评估开始追问检索成功后是否应该采纳，以及压缩后哪些答案发生翻转。建议在同一批任务上保留完整历史、压缩历史和真值证据三种输入，分别统计误用、漏用、决策翻转及成本。潜在记忆方向还需区分在线计算、离线训练与首次写入，避免把稳态加速当成全流程收益。

|序|笔记|机构节选|层级与相关性|主题|可信度|原文|
|---|---|---|---|---|---|---|
|1|[EchoAlign](01-EchoAlign.md)|Alibaba|A1 · 直接相关|个性化风格|4/5|[arXiv](https://arxiv.org/abs/2612.50284) · [PDF](sources/2612.50284.pdf)|
|2|[HyBridge](02-HyBridge.md)|腾讯优图|A1 · 弱相关但具启发性|循环状态、长上下文|4/5|[arXiv](https://arxiv.org/abs/2612.50393) · [PDF](sources/2612.50393.pdf)|
|3|[LDIS](03-LDIS.md)|NVIDIA Research|A1 · 弱相关但具启发性|长上下文训练、信息保留|4/5|[arXiv](https://arxiv.org/abs/2612.49969) · [PDF](sources/2612.49969.pdf)|
|4|[PersonalOSWorld](04-PersonalOSWorld.md)|清华大学|A2 · 直接相关|持久个人助手、授权|4/5|[arXiv](https://arxiv.org/abs/2612.51073) · [PDF](sources/2612.51073.pdf)|
|5|[RED](05-RED.md)|清华大学|A2 · 直接相关|记忆访问、证据完整性|4/5|[arXiv](https://arxiv.org/abs/2612.51072) · [PDF](sources/2612.51072.pdf)|
|6|[ICME](06-ICME.md)|Duke|A2 · 直接相关|自演化记忆、反馈过拟合|4/5|[arXiv](https://arxiv.org/abs/2612.49604) · [PDF](sources/2612.49604.pdf)|
|7|[SuperMem](07-SuperMem.md)|南洋理工大学|A2 · 直接相关|多模态记忆、版本更新|4/5|[arXiv](https://arxiv.org/abs/2612.51000) · [PDF](sources/2612.51000.pdf)|
|8|[LaMR](08-LaMR.md)|香港理工大学|A2 · 直接相关|潜在记忆、推荐|3/5|[arXiv](https://arxiv.org/abs/2612.50101) · [PDF](sources/2612.50101.pdf)|
|9|[COAT](09-COAT.md)|Simon Fraser|A2 · 直接相关|轨迹检索、多目标优化|4/5|[arXiv](https://arxiv.org/abs/2612.50514) · [PDF](sources/2612.50514.pdf)|
|10|[OmniPlex-RL](10-OmniPlex-RL.md)|南洋理工大学|A2 · 直接相关|多模态记忆、上下文压缩|3/5|[arXiv](https://arxiv.org/abs/2612.50992) · [PDF](sources/2612.50992.pdf)|
|11|[MiniMe](11-MiniMe.md)|吉林大学|A2 · 直接相关|移动助手、个性化|4/5|[arXiv](https://arxiv.org/abs/2612.49894) · [PDF](sources/2612.49894.pdf)|
|12|[Gap-Detection](12-Gap-Detection.md)|Microsoft|A2 · 直接相关|自演化助手、群体需求|3/5|[arXiv](https://arxiv.org/abs/2612.50973) · [PDF](sources/2612.50973.pdf)|
|13|[EvoCost](13-EvoCost.md)|中国人民大学|A2 · 直接相关|自演化智能体、执行经验|4/5|[arXiv](https://arxiv.org/abs/2612.50163) · [PDF](sources/2612.50163.pdf)|
|14|[COVE](14-COVE.md)|温州肯恩大学|A2 · 直接相关|持续学习、视觉指令|3/5|[arXiv](https://arxiv.org/abs/2612.50699) · [PDF](sources/2612.50699.pdf)|
|15|[Tokenization-Tax](15-Tokenization-Tax.md)|Yandex Research|A2 · 直接相关|掩码扩散语言模型、分词|4/5|[arXiv](https://arxiv.org/abs/2612.50054) · [PDF](sources/2612.50054.pdf)|
|16|[State-Writing](16-State-Writing.md)|Georgia Tech|A2 · 弱相关但具启发性|生成状态、并行解码|3/5|[arXiv](https://arxiv.org/abs/2612.49495) · [PDF](sources/2612.49495.pdf)|
|17|[GainRank](17-GainRank.md)|昆士兰大学|A2 · 弱相关但具启发性|检索记忆、边际增益|4/5|[arXiv](https://arxiv.org/abs/2612.49492) · [PDF](sources/2612.49492.pdf)|
|18|[TCAL](18-TCAL.md)|香港岭南大学|B 黑马/启发性补充 · 直接相关|对话记忆、适用性|4/5|[arXiv](https://arxiv.org/abs/2612.50226) · [PDF](sources/2612.50226.pdf)|
|19|[MM-MemAudit](19-MM-MemAudit.md)|湖南大学|B 黑马/启发性补充 · 直接相关|多模态记忆、诊断|4/5|[arXiv](https://arxiv.org/abs/2612.50504) · [PDF](sources/2612.50504.pdf)|
|20|[Decision-Instability](20-Decision-Instability.md)|内华达大学拉斯维加斯分校|B 黑马/启发性补充 · 直接相关|记忆合并、决策稳定性|4/5|[arXiv](https://arxiv.org/abs/2612.49782) · [PDF](sources/2612.49782.pdf)|
