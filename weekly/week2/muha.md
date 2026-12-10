# MUHA · 用颜色提示哪里可能画偏，能帮助人审核吗？

Sbeyti 等，arXiv，2026。[From Model Uncertainty to Human Attention: Localization-Aware Visual Cues for Scalable Annotation Review](https://arxiv.org/abs/2605.12303)

**核心价值。** 120 名参与者审核道路图像的候选框。实验用框的颜色呈现位置不确定性。提示组平均每图用时由 26.69 秒降至 24.76 秒，平均框 IoU 提高 0.70 个百分点；总体耗时差异在不同统计检验下的显著性不同。

![按任务难度比较框质量改善和逐图审核时间](figures/muha-fig4.webp)

原论文图 4，Sbeyti 等。图像取自作者论文。

**读图。** A 看修改前后的框质量变化，B 看每张图的秒数。两图横轴都按难度分层。困难图像上提示组平均快约 2.8 秒，质量差异未达显著。

**组会讨论。** 如果把类似提示用于轮廓，可以固定同一批初稿，比较显示和隐藏提示时的时间与边界质量。还需单独检查整图漏标，因为从未生成的候选不会有框色。

[返回 Week 2 索引](README.md)
