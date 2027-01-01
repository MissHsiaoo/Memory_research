# Hidden Tokenization Tax in Masked Diffusion Language Models

[arXiv](https://arxiv.org/abs/2612.50054) · [官方 PDF](https://arxiv.org/pdf/2612.50054) · [本地 PDF](sources/2612.50054.pdf) · [日报](README.md)

- v1 提交于 2026-12-31（UTC），公告日为北京时间 2027-01-01
- 作者（arXiv） Alimaskina, Ekaterina、Piskunov, Vsevolod、Molodtsov, Gleb、Beznosikov, Aleksandr
- 首页署名机构 Yandex Research、Yandex School of Data Analysis、BRAIn Lab
- A2 · 直接相关 · 掩码扩散语言模型、分词

前三节依据论文原文，后三节为阅读判断。未独立复跑实验。

## 研究问题

研究并行揭示同一词内多个片段造成的条件信息损失。

## 方法与实验

按置信度、距离和解码状态匹配词内外片段。第4页表1用相同调用次数做32词填空，对照置信度排序和打乱分组。

## 论文结论

抑制同一步揭示同词多个片段后，完整多片段词恢复率提高，外部语言模型条件困惑度下降。

## 可能影响

多语言扩散模型可联合考虑分词粒度与揭示顺序。

## 批判性思考与复现建议

比单纯置信排序更依赖词边界。固定词表规模，在无空格语言和代码中对照字符、词及随机分组。

## 证据可信度 4/5

匹配和随机分组对照能定位机制。第5页明确开放式生成迁移仍待验证。
