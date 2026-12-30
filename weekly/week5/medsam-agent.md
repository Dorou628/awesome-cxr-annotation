# MedSAM-Agent · 多轮强化学习驱动的交互式医学图像分割

Shengyuan Liu 等 · arXiv 预印本 · 2026

[MedSAM-Agent: Empowering Interactive Medical Image Segmentation with Multi-turn Agentic Reinforcement Learning](https://arxiv.org/html/2602.03320v1) · [原文 PDF](https://arxiv.org/pdf/2602.03320v1) · [代码](https://github.com/CUHK-AIM-Group/MedSAM-Agent)

## 研究问题

MedSAM-Agent 研究如何在减少工具调用的同时提高分割精度。Qwen3-VL-8B 根据原图、目标描述和历次预测掩码选择画框、正负点击或停止，分割模型按提示更新掩码。

<a name="training"></a>

## 方法

[![图 2，上排从左到右为轨迹生成、监督微调和强化学习，下排展示息肉分割的连续动作](https://arxiv.org/html/2602.03320v1/main.png)](https://arxiv.org/pdf/2602.03320v1#page=4)

**图 2 · 轨迹生成与两阶段训练。** 作者根据真实标注模拟初始框或点击，再用距离变换在漏分或多分区域选点。单步 IoU 增益不足时重新采样，最终按 IoU ≥ 0.7 筛选轨迹。

- **监督微调（SFT）**　MedSAM2 版本用 449,133 条轨迹训练 4 轮，学习根据交互历史预测下一步动作。
- **强化学习（RL）**　在约 9,000 个困难样本上，每个任务采样 8 条轨迹。GRPO 根据调用格式、最终分割质量、逐步增益、精度回落和调用成本优化策略。

<a name="ablation"></a>

## 实验结果

**[表 3 · 训练策略消融](https://arxiv.org/pdf/2602.03320v1#page=8)**　分割工具为 MedSAM2，交互轮数统计智能体操作。

| 训练方式 | 平均 Dice ↑ | 平均 IoU ↑ | 平均交互轮数 ↓ |
| --- | ---: | ---: | ---: |
| 仅 RL | 0.678 | 0.593 | 2.23 |
| 仅 SFT，混合提示 | 0.769 | 0.686 | 2.35 |
| SFT 后再做 RL | **0.794** | **0.705** | **2.11** |

**[表 2 · 跨工具迁移](https://arxiv.org/pdf/2602.03320v1#page=7)**　用 MedSAM2 训练的策略在测试时换用 SAM2，BTCV 的 Dice 从 0.773 降至 0.763，PolypGen 从 0.809 降至 0.808。

**[表 6 · 眼底与胸片](https://arxiv.org/pdf/2602.03320v1#page=22)**　MedSAM2 版本在 REFUGE 和 CXRMask 上的 Dice 分别为 0.813 和 0.930。眼底实验仅覆盖 REFUGE。

<a name="cases"></a>

[![图 4，五个病例从原图、逐轮绿色预测到蓝色真实标注的对照](https://arxiv.org/html/2602.03320v1/case_study.png)](https://arxiv.org/pdf/2602.03320v1#page=23)

**图 4 · 多轮修正。** 第三行左心室 MRI 的 IoU 从 0.1153 提高到 0.7901，再到 0.9189。绿色为预测掩码，蓝色为真实标注。

## 对我们毕设的启发

论文验证了单张图像内的迭代修正，未评估跨病例学习。可在 [K-Prism 交互实验](../week3/k-prism.md#model-comparison)中分别记录当前图的单次点击收益，以及更新参考库或参数后新患者的初稿 Dice 和人工点击次数。

---

图 2、图 4 和表格数据均引自 Liu 等的原文。

[返回 Week 5 索引](README.md) · [返回仓库首页](../../README.md)
