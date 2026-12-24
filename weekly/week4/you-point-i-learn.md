# You Point, I Learn · 上一张图的纠错能帮下一张少点几次吗？

Wentian Xu、Ziyun Liang、Harry Anthony、Yasin Ibrahim、Felix Cohen、Guang Yang、Konstantinos Kamnitsas，牛津大学，ICLR 2026。

[You Point, I Learn: Online Adaptation of Interactive Segmentation Models for Handling Distribution Shifts in Medical Imaging](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8e5e1e120afdbd8700ee4ce8c42f2bf5-Abstract-Conference.pdf) · [原文 PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf) · [官方代码 OAIMS](https://github.com/WenTXuL/OAIMS)

**换一台眼底相机，模型可能反复把视杯边界画错。医生修好第一张后，第二张的第一次点击能否更准？** 在 PAPILA 上，只在每张图结束后更新参数，视杯第一次点击的平均 Dice 就从 60.3% 提高到 73.0%。因为本图的更新发生在评分之后，这个对照能帮助我们看清之前图片的修正留下了什么。

## 一次点击怎样变成训练信号

[![OAIMS 方法图，交互中利用相邻两次预测更新参数，交互后用终稿监督早期预测](https://raw.githubusercontent.com/WenTXuL/OAIMS/main/mainfigure.png)](https://github.com/WenTXuL/OAIMS/blob/main/mainfigure.png)

*图源为 Xu 等的 [OAIMS 官方仓库](https://github.com/WenTXuL/OAIMS)。对照[论文第 2.4 节](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf#page=4)，沿着一次点击和一张图结束两个时点读。*

| 更新时间 | 用什么指导哪一次预测 | 何时能看到收益 |
| --- | --- | --- |
| 交互中（MI） | 第 4 次点击后的临时掩码作为伪标签，监督只看过前 3 次点击的预测。更新后用全部 4 次点击再算一次，向用户展示。 | 当前图和后续图 |
| 交互后（PI） | 把最终掩码当作伪标签，先训练模型用首次定位点击复现终稿，再根据初稿与终稿的差异模拟纠错点击，训练模型响应修正。 | 后续图 |

**为什么要重新模拟点击？** 如果把生成终稿的全部点击原样输入，再要求模型复现同一份终稿，能学到的东西很少。作者在漏分和误分区域重新取点，让模型练习怎样从另一个交互过程得到同一结果。PI 每张图做两次反向传播。原文的 PI 和 MI 都更新全部参数。

## 点击附近哪些像素更可信

[公式 1–5](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf#page=4) 把整张图的 Dice–Focal 损失和点击附近的额外惩罚结合起来。

$$
L_{total}=L_{DF}+\beta L_{CCG}
$$

假设医生在病灶边缘补了一个前景点。离点击越近，高斯权重越大，但点击附近也可能有正常组织。作者只对伪标签中与点击同类的像素追加交叉熵损失。MI 只围绕最新一次点击计算这部分损失。这个做法仍然依赖伪标签质量，医生点对了一个位置，并不能保证整张图已标全。

[表 7](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf#page=9) 在 ATLAS 上给出了一个对照。PI 和 MI 联用时，完整方法的 Dice 为 86.0%，去掉类别筛选后为 80.7%，去掉高斯加权后为 79.8%。

## 表 1 到表 3 哪些收益来自之前的图

作者按顺序处理目标域图像，默认每张模拟 10 次点击。下表摘自[表 1、2](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf#page=7)和[表 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf#page=8)，每格依次为第 **1 / 5 / 10** 次点击后的平均 Dice（%）。三列使用同一类经过点击中心高斯损失预训练的交互式 U-Net。

| 任务 | 冻结参数 ICNN* | 仅交互后更新 PI | PI + MI |
| --- | --- | --- | --- |
| PAPILA 视盘 | 88.3 / 92.6 / 94.6 | 94.1 / 96.1 / 97.0 | 94.7 / 96.5 / 97.5 |
| PAPILA 视杯 | 60.3 / 70.2 / 77.1 | 73.0 / 80.0 / 85.8 | 73.0 / 81.0 / 86.2 |
| BraTS T1 胶质瘤 | 20.7 / 46.8 / 62.5 | 61.1 / 72.4 / 78.9 | 71.2 / 83.4 / 88.0 |
| ATLAS T1 卒中病灶 | 40.6 / 46.8 / 52.1 | 62.7 / 77.0 / 81.8 | 66.4 / 82.2 / 86.0 |

**逐点击更新值不值得做？** 在 PAPILA 视杯上，加入 MI 后第 5 次点击只多了 1.0 个百分点。在 BraTS T1 上，同一差值达到 11.0 个百分点。选择更新时间前，值得先按任务测量增益。MI 的参数还会传给下一张图，所以两列之差同时包含当次修正和此前更新的影响。

**这些数字能说明省了多少次点击吗？** PAPILA 视杯上，PI 点击 5 次的平均 Dice 已超过冻结模型点击 10 次的结果。但均值跨过某个阈值，不代表每张图都能少点 5 次。还要逐图统计首次达标的点击数，并单列预算用完仍未达标的比例。

## 从视盘到多发病灶还有多远

[实验设置](https://proceedings.iclr.cc/paper_files/paper/2026/file/8e5e1e120afdbd8700ee4ce8c42f2bf5-Paper-Conference.pdf#page=5)覆盖 5 个眼底数据库和 4 个脑 MRI 数据库。眼底任务只分视杯和视盘。脑 MRI 每例选取病灶面积最大的二维切片，BraTS 和 TBI 的多个病灶类别合并成一个前景类。原文没有测试胸片。

对一张有多处微小出血的眼底图，标注者可能只修正了最明显的一处。如果把其余漏标区域当作背景写入参数，后续图像可能继续漏检。这个风险需要专门验证。除了整图 Dice，还应检查按病灶大小分组的召回率和无病灶图像上的误报。

## 对我们毕设的启发

先在 [K-Prism](../week3/k-prism.md) 上检验一个问题。**固定单张参考图，利用上一位患者的终稿更新参数，能否让下一位患者的零点击初稿更准？**

1. **固定输入。** 按患者划分数据，参考图来自独立样例库。冻结组与更新组使用相同初始权重、参考图、患者顺序和模拟点击规则。
2. **先预测，再反馈。** 两组都先保存零点击初稿，再模拟人工修正。真实掩码只供评分和点击模拟器使用，模型只能得到交互产生的终稿。若直接用真实掩码训练，单列为完整监督对照。
3. **只改变是否更新。** 对照组冻结权重，实验组在每张图结束后，用终稿监督零点击初稿并更新一次。这是借鉴 PI 的简化实验，原论文从首次定位点击开始，且还有第二次更新。
4. **在新患者上计分。** 按标注进度比较零点击 Dice、达到目标 Dice 的累计点击数、未达标率和更新耗时。用多个患者顺序重复实验。眼底与胸片分别报告，先跑通视盘和肺野，再单独验证小病灶。

这组实验只检验参数更新带来的跨图收益。要进一步验证上下文知识是否内化，可以在同一批留出患者上分别换用更少或不同的参考图，检查更新后的绝对精度和对参考变化的敏感性。再按[第四周的四组对照](self-evolving-agents.md#对我们毕设的启发)拆分动态参考库和参数更新各自的贡献。

---

[ExiL · 终稿与修正轨迹](exil.md) · [CD-MIM · 上下文蒸馏](cd-mim.md) · [返回 Week 4 索引](README.md) · [返回仓库首页](../../README.md)
