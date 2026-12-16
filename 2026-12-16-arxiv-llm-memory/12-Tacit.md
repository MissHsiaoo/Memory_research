# 12. Tacit: Learning to Learn from a Poor Gradient for Forward-Only Document Internalization

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.23880v1)；[官方 PDF](https://arxiv.org/pdf/2612.23880v1)；[仓库 PDF](papers/2612.23880.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Gu, Zhiyuan、Hu, Xinxin、Chen, Zehan、Que, Maofei、Ning, Weiyu、Wang, Zicun、Deng, Zherui、Luo, Cen、Hu, Yao、Jiang, Xiaolong、Li, Pan。
- 机构：Xiaohongshu；Georgia Institute of Technology。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：直接相关；latent memory；document internalization。
- 阅读证据：可访问完整官方 PDF，共 30 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**将文档编译为定长适配器，在部署时只做前向迭代更新，不保留原文或其 KV。

## 2. 怎么做、实验如何设计

**论文证据：**共享低秩键矩阵、每文档保存内容矩阵；四遍流式读取产生白化 pseudo-gradient，并在离线元训练时适应该近似规则。评估正确文档 F1、错配文档 F1、二者差值 binding 与无关知识 protection；比较 D2L、SHINE、同数据训练版本和精确梯度方法，含 LongBench 与跨领域 QA。

## 3. 结论

**论文证据与适用边界：**2B 主机平均 F1 46.10、binding 33.33；8K ICL 平均 F1 64.23，说明压缩仍有质量损失。每文档状态 15.3MB，长文编译峰值内存 7.8GiB；部分配对检验经多重比较校正。

## 4. 未来影响

**评析/推断：**为常数容量参数化记忆提供可部署训练思路，binding/protection 双指标也有助于识别假记忆收益。

## 5. Critical thinking

**评析与复现建议：**前向更新不代表离线训练无反传；四遍读取有额外延迟，固定秩限制容量，多文档删除需重建。建议做连续写入、冲突更新和可验证遗忘实验，并对等比较完整 ICL/RAG 的总存储、问答次数和错误溯源能力。

## 6. 可信度判断

**4/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。证据覆盖较充分，但缺少本次独立复现，结果仍是作者报告。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
