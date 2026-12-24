# You Point, I Learn · 从交互纠错中在线更新分割模型

Wentian Xu 等 · ICLR 2026 · OAIMS

[You Point, I Learn: Online Adaptation of Interactive Segmentation Models for Handling Distribution Shifts in Medical Imaging](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8e5e1e120afdbd8700ee4ce8c42f2bf5-Abstract-Conference.html) · [原文 PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf) · [官方代码 OAIMS](https://github.com/WenTXuL/OAIMS)

## 研究问题

当成像设备或目标人群发生变化时，交互式分割模型可能在不同图像上反复犯相似的错误。OAIMS 研究如何利用已有的纠错点击改进后续预测，以及在一张图的交互过程中更新参数能带来多少额外收益。

## 方法

<a name="一次点击怎样变成训练信号"></a>

模型将获得更多点击后的预测当作临时监督信号，即伪标签。两种方式都更新全部参数，并将更新保留到下一张图，训练时还会对点击附近的同类像素加大权重。

| 更新时机 | 监督方式 | 最早受益的预测 |
| --- | --- | --- |
| 图后更新（PI） | 用最终预测监督仅有第一次点击时的分割，再模拟纠错点击，学习逐步逼近终稿 | 下一张图的首击 |
| 交互中更新（MI） | 例如用第 4 次点击后的预测监督只看过前 3 次点击的预测，更新后再用全部 4 个点重新分割 | 当前图的第 4 次点击 |

[![OAIMS 对照图，分别展示交互中更新和图后更新的监督信号](figures/oaims-method.png)](https://github.com/WenTXuL/OAIMS/blob/main/mainfigure.png)

*图源为 Xu 等的 [OAIMS 官方仓库](https://github.com/WenTXuL/OAIMS)。两条路径使用不同阶段的预测作为伪标签，均可能保留尚未纠正的错误。*

## 实验设计

作者在 5 个眼底数据集和 4 个脑部 MRI 数据集上，使用同一预训练交互式 U-Net，按顺序处理图像，每张模拟 10 次点击。对照组分别冻结参数、仅图后更新、同时进行图后和交互中更新。MRI 实验选取病灶面积最大的二维切片。

## 主要结果

<a name="表-1-到表-3-哪些收益来自之前的图"></a>

[原文表 1–3](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf#page=7) 的代表性结果。每格为**首击 / 第五击的平均 Dice（%）**。

| 数据集与目标 | 冻结参数 | 仅 PI | PI + MI |
| --- | ---: | ---: | ---: |
| PAPILA 视杯 | 60.3 / 70.2 | 73.0 / 80.0 | 73.0 / 81.0 |
| PAPILA 视盘 | 88.3 / 92.6 | 94.1 / 96.1 | 94.7 / 96.5 |
| BraTS T1 胶质瘤 | 20.7 / 46.8 | 61.1 / 72.4 | 71.2 / 83.4 |

仅做图后更新，视杯首击 Dice 就提高了 **12.7 个百分点**，体现了前序图像的贡献。在 PI 基础上加入 MI，第五击 Dice 在视杯上仅再提高 1.0 个百分点，在胶质瘤上则提高 11.0 个百分点。交互中更新的额外价值因任务而异。

## 对我们毕设的启发

[本周实验第 3 节](experiments.md) 中，眼底适配后，视杯第五击 Dice 在仅 PI 和 PI + MI 下分别为 0.742 和 0.738。后续可先验证图后更新能否稳定改善新病例的首击，再比较加入 MI 后的达标点击数和每次点击的等待时间，判断额外计算是否值得。

[返回第四周索引](README.md)
