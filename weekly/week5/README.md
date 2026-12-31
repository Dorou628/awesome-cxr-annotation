# Week 5 · 医学图像分割中的多轮交互与轮廓生成

2026 年 12 月 28 日–2027 年 1 月 1 日

## 文献依据

| 研究 | 主要发现 | 图表与分析 |
| --- | --- | --- |
| [MedSAM-Agent](medsam-agent.md) | 在监督微调基础上加入强化学习，平均 Dice 提高 2.5 个百分点，智能体平均交互减少 0.24 轮。 | [图 2 方法](medsam-agent.md#training) · [表 3 消融](medsam-agent.md#ablation) · [图 4 案例](medsam-agent.md#cases) |
| [SegScale](segscale.md) | 直接生成轮廓坐标。加入强化学习后，公共基准平均 Dice 从 75.08% 升至 80.62%，但外部胸片气胸 Dice 仅为 39.97%。 | [图 1 方法](segscale.md#training) · [图 3 规模与强化学习](segscale.md#scaling) · [图 2 与病灶对照](segscale.md#cases) |

[上周的调研记录](../week4/README.md) · [返回仓库首页](../../README.md)
