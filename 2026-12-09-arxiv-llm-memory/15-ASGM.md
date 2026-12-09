# 15. ASGM: Agent System Gödel Machine

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.12732) · [官方 PDF](https://arxiv.org/pdf/2612.12732) · [仓库 PDF](pdfs/2612.12732.pdf)
- 正式公告批次：2026-12-09 New submissions；对应北京时间2026-12-09（美国东部12月8日晚间）。
- v1 提交日期：2026-12-08，依据官方PDF首页版本戳；未核验精确提交时刻。提交日期与公告日期不同。
- 作者：Minxi Yan, Changzhi Liu, Yilun Liu, Mengyue Wang, Zefeng Wang, Sikuan Yan, Xiaowen Ma, Zixuan Cao, Yunpu Ma
- 机构：香港中文大学；LMU Munich；电子科技大学；Personal World Labs；MCML；Technical University of Munich
- 机构证据：PDF 第1页署名/页脚（已视觉复核）；不根据作者姓名推断任职。
- 机构优先级：A：一流高校/研究机构参与
- 研究标签：演化记忆；多智能体组织
- PDF 核验：23页，PDF头/结束标记正常，PyMuPDF与pypdf页数一致，全页文本可读取。

## 1. 做了什么

将整个多智能体系统作为自我改进对象，允许角色和协调机制随经验演化。

## 2. 怎么做、实验如何设计

保存可执行系统快照，父节点修改自身副本；受保护评估器与搜索代码禁止修改。单任务workspace结束即丢弃，跨谱系Evolution Memory追加记录成功、失败与拒绝的变异。三基准三骨干比较。 主表使用 SWE-bench Verified-60、Polyglot-60和DeepPlanning选择集；另有冻结节点的完整/留出评估。演化各配置3次，但组织分析及消融只取首轮。

## 3. 结论：论文直接证据

表1中 DeepSeek 在 DeepPlanning 从28.9到47.8（相对65.4%），与CORAL相同；Qwen3.6的Polyglot从56.7到95.0（表中相对67.5%）。因此摘要所写65.4%不能当作表中严格最大值。不同列并非全部优于竞争方法，如Qwen3.6的SWE选择集落后CORAL。

## 4. 未来影响：本报告推断

推断：可把记忆的使用单位从单个智能体扩展到团队组织与角色分工；评估时必须计入搜索预算和选择集重用。

## 5. Critical thinking：本报告分析与复现实验建议

主表报告按选择分数选出的节点，不能直接等同未见测试泛化；论文明确将 DeepPlanning post split排除在选择与诊断之外。建议核验完整基准/留出结果与等搜索预算，只改提示、角色或演化记忆分别消融；审计跨谱系记忆是否携带具体任务答案。摘要与表1最大相对提升口径存在不一致。

## 6. 可信度判断

**3/5。** 已核验PDF首页署名，阅读方法、实验设置与部分主要结果；未逐项复核全部附录或运行代码。优点是给出明确对照与实验协议；局限和需复测的关键条件见第5节，当前评分保持3/5。

机构优先级与证据可信度独立。评分依据论文材料，不代表独立复现或对未读附录的认可。
