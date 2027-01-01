# The First Tap Is Personal: Stage-Aware Personalization for Small Mobile GUI Agents

[arXiv](https://arxiv.org/abs/2612.49894) · [官方 PDF](https://arxiv.org/pdf/2612.49894) · [本地 PDF](sources/2612.49894.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Zhao, Jiaxing、Zha, Qian、Hu, Jifeng、Liu, Shaoteng、Wang, Hanwen、Lei, Yuzhen、Liu, Shuangxue、Zhang, Haoran、Xie, Hongbin、Song, Xuan
- 首页署名机构 吉林大学、西北工业大学、北京大学
- A2 · 直接相关 · 移动助手、个性化

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

定位用户历史在哪一步最有用。

## 方法与实验

从日志回溯构造模糊指令和个人证据，共享参数学习处理歧义，仅首步读取个人信息。第6页用775条轨迹测试并交换用户历史。

## 论文结论

AndroidIntent 的用户宏平均累计成功率为50.95%，每步724个提示词元。换成他人历史后增益消失。

## 可能影响

可减少连续界面操作反复读取私人信息的需要。

## 批判性思考与复现建议

相较逐步检索，首步门控假设后续没有新的偏好分叉。加入中途选择联系人或账户的任务并在线回放。

## 证据可信度 4/5

错配历史对照能检验个体信号。第9页注明离线轨迹无法完整反映早期错误传播。
