# 16. dLLMSlice: Elastic SM Partitioning and Layer-Preemptible Refresh for Diffusion LLM Serving

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.13541) · [官方 PDF](https://arxiv.org/pdf/2612.13541) · [仓库 PDF](pdfs/2612.13541.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Mona Moghadampanah, Adib Rezaei Shahmirzadi, Farhana Amin, Dimitrios S. Nikolopoulos
- 机构：Virginia Tech
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：一流高校/研究机构参与
- 研究标签：diffusion LLM；KV调度
- PDF 核验：12页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

按Transformer层切分Refresh执行，让扩散模型的Refresh与Reuse弹性共享GPU。

## 2. 怎么做、实验如何设计

LayerRefresh支持层边界抢占和SM重分配，不重算已完成层；按剩余工作量调度并随等待提升优先级。A100上LLaDA-8B/Dream-7B三负载，L40S上LLaDA。 每次300请求、泊松到达、固定工作负载输出预算，3个到达/顺序随机种子；SLO默认独占平均延迟的2倍。

## 3. 结论：论文直接证据

80%延迟SLO达标目标下容量较Sangam提升7–30%（A100）；高负载goodput提升15–45%，但长上下文摘要尾延迟可增加19%。

## 4. 未来影响：本报告推断

推断：可减少扩散LLM服务中KV刷新造成的队头阻塞；其贡献是资源调度，不是长期语义记忆提升。

## 5. Critical thinking：本报告分析与复现实验建议

吞吐收益不等于所有延迟改善。应同时呈现SLO、吞吐和长请求公平性，测多租户、不同块大小和新GPU架构；系统调度不能被描述为记忆语义能力提升。

## 6. 可信度判断

**3/5。** 已核验PDF首页署名，阅读方法、实验设置与部分主要结果；未逐项复核全部附录或运行代码。优点是给出明确对照与实验协议；局限和需复测的关键条件见第5节，当前评分保持3/5。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
