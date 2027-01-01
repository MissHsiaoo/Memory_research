# Information-Constrained Memory Evolution for Self-Improving Language Agents

[arXiv](https://arxiv.org/abs/2612.49604) · [官方 PDF](https://arxiv.org/pdf/2612.49604) · [本地 PDF](sources/2612.49604.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Lu, Yiyi、Qiu, Jiayi、Shao, Wanru、Zhu, Ruihan、Hu, Saisai、Zhang, Xander
- 首页署名机构 Duke、北卡教堂山、Northeastern、武汉大学、Pace、NUS
- A2 · 直接相关 · 自演化记忆、反馈过拟合

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

限制记忆编辑器反复使用评测反馈时学到的偶然规律。

## 方法与实验

固定行动模型与检索器，在相同任务上比较编辑前后整个记忆库，限制反馈比特数。第7页表1报告十次配对运行的置信区间。

## 论文结论

Qwen3-14B 相比 Auto-Dreamer 在未见 ALFWorld 和 ScienceWorld 上成功率提高3.9和5.9个百分点。

## 可能影响

可把反馈容量列为自改进实验的控制变量。

## 批判性思考与复现建议

相比逐条评价经验，整库评估更能捕捉干扰。固定编辑次数，交叉改变反馈位数和任务复用率，测验证与留出差距。

## 证据可信度 4/5

配对运行与迁移测试有说服力。过度估计的期望界无法保证每次编辑都安全。
