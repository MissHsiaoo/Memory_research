# 18. LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.12681) · [官方 PDF](https://arxiv.org/pdf/2612.12681) · [仓库 PDF](pdfs/2612.12681.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan, Drew Gjerstad, Andrew Mendez, Ami Britti Antoni Gnanaraj, Mingyu Kang, Benjamin Leinwand, Andrew Adams Schoen, Furong Huang
- 机构：University of Maryland；All Purpose AI
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：一流高校/研究机构参与
- 研究标签：弱相关但具启发性；latent通信；状态审计
- PDF 核验：45页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

在潜在多智能体通信的决策边界读取内部状态并触发安全干预。

## 2. 怎么做、实验如何设计

单元内部latent通信，单元之间文本通信；可学习query池化变长轨迹，经MLP对齐到冻结Llama Guard中间空间，仅训练读出。用验证集良性误报率选择阈值，在5骨干及未见结构评估。 五骨干各训练独立监控器；HarmBench、StrongREJECT、OR-Bench-Hard-1K、PHTest的四类失败率平均为MFR，另测GPQA-Diamond/MMLU-Pro效用。监控器3种子，阈值按验证集良性假阳性率选定。

## 3. 结论：论文直接证据

Qwen3-4B平均失败率相对未防御LatentMAS减少36.2%，并检验未见单元规模与通信图迁移。

## 4. 未来影响：本报告推断

推断：提供在潜状态跨智能体传递前进行审计的接口，可能启发latent memory读出监控，但长期记忆适用性未验证。

## 5. Critical thinking：本报告分析与复现实验建议

不是长期记忆基准。冻结审查器与自动标签可能带来共享盲区；验证误报率不保证部署误报率。可用于研究隐藏记忆的审计接口，但需验证跨模型状态分布与适应性攻击。

## 6. 可信度判断

**3/5。** 已核验PDF首页署名，阅读方法、实验设置与部分主要结果；未逐项复核全部附录或运行代码。优点是给出明确对照与实验协议；局限和需复测的关键条件见第5节，当前评分保持3/5。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
