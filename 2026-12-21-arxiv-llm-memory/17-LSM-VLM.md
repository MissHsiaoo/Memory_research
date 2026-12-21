# LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning

[arXiv](https://arxiv.org/abs/2612.30223) · [官方 PDF](https://arxiv.org/pdf/2612.30223) · [本地 PDF](sources/2612.30223.pdf) · [日报](README.md)

- 首次提交 2026-12-18（v1，UTC） · 公告 2026-12-21（北京时间）
- 作者（arXiv） Liu, Jiageng、Savaliya, Nirav、Siddiqui, Faizan、Chada, Sahith Reddy、Sachdeva, Enna
- 首页署名机构 UCLA、Honda Research Institution US
- 机构优先级 A2 · 弱相关但具启发性 · 空间记忆、写入验证
- 依据为 23 页原文。前三节概述作者研究及报告结果，后三节为阅读判断，未独立复跑。

## 1. 研究问题

限制生成视角中的虚构物体进入长期场景图。

## 2. 方法与实验设计

短时鸟瞰图提供几何支持，长期图选目标。有观测就取帧，否则用世界模型生成。第5和8页比较写入门控、更新频率及调用次数。

## 3. 论文结论

VSI-Bench 得分69.2%，较微调骨干高7.7个百分点。复用观测使每题世界模型调用由2.4降至1.7。

## 4. 可能影响

文本助手也可分别保存观测和推测，转为事实前要求独立支持。

## 5. 批判性思考与复现建议

与直接写入生成结果相比，几何门控依赖覆盖度。按可见面积分组，注入错误物体并跟踪后续问答污染。

## 6. 证据可信度 3/5

写入消融揭示成本与准确率变化。第8页指出低覆盖区域仍会留存错误，向文本迁移尚属推断。
