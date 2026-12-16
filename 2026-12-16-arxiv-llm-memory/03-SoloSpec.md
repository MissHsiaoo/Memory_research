# 03. SoloSpec: Turning Any LLM into Its Own Diffusion Drafter

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.23239v1)；[官方 PDF](https://arxiv.org/pdf/2612.23239v1)；[仓库 PDF](papers/2612.23239.pdf)
- 首次提交日期：2026-12-14。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Molchanov, Pavlo、Taghibakhshi, Ali、Fang, Gongfan、Fu, Yonggan、Liu, Shih-Yang、Jiang, Jindong、Whalen, Lexington、Cai, Ruisi、Arriola, Marianne、Ku, Pin-Jui、Guo, Hao、Yu, Chenhan、Oswald, Nicolai、Skliar, Andrii、Kautz, Jan。
- 机构：NVIDIA。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：直接相关；diffusion LLM；self-speculation。
- 阅读证据：可访问完整官方 PDF，共 27 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**在冻结自回归模型上训练 LoRA，使同一个模型能够双向并行起草，再关闭适配器做因果验证。

## 2. 怎么做、实验如何设计

**论文证据：**起草与验证共享底座和前缀 KV；利用验证器预测分布进行 carry，并用 LiteTree 重排候选。正文讨论精确接受/拒绝采样、双 pass 和单 pass 调度，以及低精度起草。实验覆盖七个至 35B 的 dense、MoE、hybrid、looped 等目标和三类 GPU，并含长上下文与 agentic prompts。

## 3. 结论

**论文证据与适用边界：**论文报告长上下文接受长度、参数开销和实际速度收益；图 1 中 Qwen3.8-27B 的相对 AR 加速为 3.07 倍。该数字有具体硬件、精度与负载前提，不能作为普适速度承诺。

## 4. 未来影响

**评析/推断：**为在现有 AR 模型上使用 diffusion 式并行提议提供低改造成本路线，也说明跨步缓存可服务生成加速。

## 5. Critical thinking

**评析与复现建议：**精确性来自验证过程而非起草正确性，须核对实现的采样分布与量化验证器基准一致。小批量带宽瓶颈下的优势可能不适用于高并发或计算受限负载。建议测 batch/上下文/拒绝率网格及 p95 延迟，并把适配器训练、权重副本与 KV 节省一并计入成本。

## 6. 可信度判断

**4/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。证据覆盖较充分，但缺少本次独立复现，结果仍是作者报告。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
