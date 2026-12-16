# 18. Factorized Fast Memories for Linearizing Vision Transformers

- arXiv：[摘要与版本](https://arxiv.org/abs/2612.23861v1)；[官方 PDF](https://arxiv.org/pdf/2612.23861v1)；[仓库 PDF](papers/2612.23861.pdf)
- 首次提交日期：2026-12-15。官方公告批次：2026-12-16（北京时间同日；冬令时公告通常为 09:00），已在官方 New submissions 核验。
- 作者：Mao, Yuxin、He, Yuting、Qin, Zhen、Zhou, Jinxing、Dai, Yuchao、Tian, Yonghong。
- 机构：Peking University；Northwestern Polytechnical University；TapTap；Hefei University of Technology。机构依据：官方 PDF 首页署名；未按作者姓名猜测。
- 机构优先级：P1 优先机构；研究标签：弱相关但具启发性；fast weights；associative memory。
- 阅读证据：可访问完整官方 PDF，共 10 页；本评析依据正文方法、实验、相关结果表和局限，未独立运行作者代码。以下“论文证据”与“评析/推断”分开。

## 1. 做了什么

**论文证据：**将视觉 Transformer 的 fast learner 分解为共享图像特征映射和多个独立关联状态，减少不同区域互相覆盖。

## 2. 怎么做、实验如何设计

**论文证据：**通过学习写入分配将 patch 分入 memory banks，再按内容地址读取。按 T5 线性化协议继承预训练权重并微调，测 DeiT ImageNet 分类、DiT-XL/2 和 SD3.5 生成；消融 bank 数并统计吞吐及显存。

## 3. 结论

**论文证据与适用边界：**DeiT-S 79.41% 对 T5 的 79.00%；DiT FID 2.40 对 T5 的 3.21。短序列 softmax 更快，约 1K–1.3K token 后 Triton 实现才体现吞吐优势，不能笼统宣称全长度加速。

## 4. 未来影响

**评析/推断：**多 bank 加共享特征可能为 LLM latent memory 的容量/干扰分解提供结构启发。

## 5. Critical thinking

**评析与复现建议：**尚无语言记忆证据，视觉单图内更新不同于跨会话持久记忆；部分基线取自既有报告。建议移植到同预算语言模型，控制总状态参数，测内容寻址冲突、多任务干扰和长序列精确召回。

## 6. 可信度判断

**3/5。**机构优先级不参与证据评分。优点是全文提供可检查的方法与对照实验，且本笔记引用的是具体设置下的结果；主要局限见第 5 节。结论受到样本、对照公平性或适用范围的明显限制，宜先复现关键消融再用于系统设计。评分仅评价本文主张的现有支持力度，不是对机构或论文潜力的评级。
