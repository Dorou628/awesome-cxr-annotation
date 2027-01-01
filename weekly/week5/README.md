# Week 5 · 医学图像分割中的多轮交互与轮廓生成

2026 年 12 月 28 日–2027 年 1 月 1 日

**[本周实验记录](experiments.md)**　[任务微调](experiments.md#tune) · [整网更新](experiments.md#whole) · [逐批学习](experiments.md#stream) · [主动询问](experiments.md#ask) · [第四击](experiments.md#fourth) · [策略消融](experiments.md#agent) · [其他方向](experiments.md#other)

## 文献依据

| 研究 | 主要发现 | 图表与分析 |
| --- | --- | --- |
| [MedSAM-Agent](medsam-agent.md) | 在监督微调基础上加入强化学习，平均 Dice 提高 2.5 个百分点，智能体平均交互减少 0.24 轮。 | [图 2 方法](medsam-agent.md#training) · [表 3 消融](medsam-agent.md#ablation) · [图 4 案例](medsam-agent.md#cases) |
| [SegScale](segscale.md) | 直接生成轮廓坐标。加入强化学习后，公共基准平均 Dice 从 75.08% 升至 80.62%，但外部胸片气胸 Dice 仅为 39.97%。 | [图 1 方法](segscale.md#training) · [图 3 规模与强化学习](segscale.md#scaling) · [图 2 与病灶对照](segscale.md#cases) |
| [MemSeg-Agent](memseg-agent.md) | 心脏超声跨域实验中，加入模拟纠正后平均 Dice 从 19.79% 升至 77.93%。合并相似记忆比直接追加少存 56.6% 的条目，平均 Dice 低 0.31 个百分点。 | [图 1 三种记忆](memseg-agent.md#memory) · [表 2 跨域适配](memseg-agent.md#transfer) · [表 3 记忆合并](memseg-agent.md#ablation) · [眼底检索假设](memseg-agent.md#retrieval) |
| [MedVol-R1](medvol-r1.md) | 让 Qwen 选 CT 切片并画框，再由冻结的 MedSAM2 传播。追加 GRPO 后，三项任务 Dice 分别提高 4.34、2.20 和 9.25 个百分点。 | [图 1 策略与奖励](medvol-r1.md#training) · [表 1 三维分割](medvol-r1.md#results) · [表 2 奖励消融](medvol-r1.md#ablation) · [选图实验](medvol-r1.md#retrieval) |
| [PromptPilot](promptpilot.md) | 自动增删 SAM 提示点。四项医学分割平均 mIoU 从 61.3% 升至 62.9% 的增益来自加入留一法，多智能体分工的独立作用仍需对照。 | [图 2 方法](promptpilot.md#training) · [表 1 医学分割](promptpilot.md#results) · [表 3 消融](promptpilot.md#ablation) · [选图实验](promptpilot.md#retrieval) |

[上周的调研记录](../week4/README.md) · [返回仓库首页](../../README.md)
