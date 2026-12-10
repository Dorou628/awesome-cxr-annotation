# MultiverSeg · 怎样让第一张图的修订帮到第二张？

Wong 等，ICCV，2025。[MultiverSeg: Scalable Interactive Segmentation of Biomedical Imaging Datasets with In-Context Guidance](https://openaccess.thecvf.com/content/ICCV2025/papers/Wong_MultiverSeg_Scalable_Interactive_Segmentation_of_Biomedical_Imaging_Datasets_with_In-Context_ICCV_2025_paper.pdf) · [项目与演示](https://multiverseg.csail.mit.edu/)

## 研究问题

在一批图像上标同一种结构时，人常常要反复示范同一种边界。能否从一张已标图都没有的状态开始工作，又让第十张图自动用上前九张的经验，减少为达到同一轮廓质量所需的操作？

## 方法与流程

1. **先学会使用示例。** 训练时从一个分割任务中抽取目标图和数量可变的已标样例，模拟点击或涂画，以参考掩码监督每一轮预测。这样模型既见过没有样例的情况，也见过示例逐渐丰富的情况。
2. **同时读取两类输入。** 目标分支接收当前图、正负提示和上一版预测；上下文分支读取已完成图像与掩码。网络采用类似 U-Net 的编码器和解码器。多尺度 CrossBlock 将目标特征与每个样例的特征配对，再汇总信息，使上下文可以影响新图的轮廓。
3. **逐张复用。** 第一张靠交互完成，确认后把图与掩码加入样例集。下一张可以先由模型生成初稿，再继续点选。使用期间模型权重固定，变化的是输入给它的样例。

![当前图的交互、历史图像与掩码，以及随任务推进变化的点击量](figures/multiverseg-fig1.webp)

原论文图 1，Wong 等。图像取自作者论文。

**读图。** 左图两组输入对应不同时间尺度：点和涂画修正当前图，已确认的图像与掩码帮助后续图。右图横轴是批次中第几张图，纵轴是达到目标 Dice 的点击数。

## 实验结果

作者在训练时未见的生物医学任务上模拟整批分割，比较普通交互工具 ScribblePrompt 和能积累样例的 MultiverSeg。达到 **Dice 0.90** 时，MultiverSeg 所需的**整批点击总量减少 36%，涂画步数减少 25%**。这是两种操作方式各自相对基线的降幅。图 1 右侧还能看到收益如何积累：样例少时仍需较多纠正，随着已完成图像增加，每张所需的点击数总体下降。

这些结果回答了“同等质量下少操作几次”。真实使用还要计入辨认错误、检查样例和提交的时间。[作者的架构与评测说明](https://multiverseg.csail.mit.edu/)

**组会讨论。** 经审核的一张好样例，能否让新手少改几次同类边界？实验要把首张样例的制作时间算进去。论文使用模拟交互，36% 衡量点击量。

[返回 Week 2 索引](README.md)
