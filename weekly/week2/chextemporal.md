# CheXTemporal · 同一病变在两次检查之间怎样变化？

Prakash 等，arXiv，2026，v2。[CheXTemporal: A Dataset for Temporally-Grounded Reasoning in Chest Radiography](https://arxiv.org/abs/2605.11304v2)

**核心价值。** 在前后两张胸片上对应具体区域，才能描述一处病灶持续存在、另一处新发等情况。这项工作提供了带区域对应关系和变化标签的数据，也分别评估了变化分类和定位。

![同一患者的前后片、区域配对与变化标签](figures/chextemporal-fig1.webp)

原论文图 1，Prakash 等。图像取自作者论文。

**读图。** 看上半部 Gold。沿同一种所见右侧的两条分支看，旧片与当前片上的框如何配对？哪一个只在当前片有框？再对照下半部 Silver，区分专家核验资料与自动生成的区域线索。

**组会讨论。** 有配对旧片时，可以提示人优先核对发生变化的位置。单张图像没有时间参照；原文的区域框和变化标签也无法直接充当像素级分割参考。

[返回 Week 2 索引](README.md)
