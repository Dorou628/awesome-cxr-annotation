# MultiverSeg · 怎样让第一张图的修订帮到第二张？

Wong 等，ICCV，2025。[MultiverSeg: Scalable Interactive Segmentation of Biomedical Imaging Datasets with In-Context Guidance](https://openaccess.thecvf.com/content/ICCV2025/papers/Wong_MultiverSeg_Scalable_Interactive_Segmentation_of_Biomedical_Imaging_Datasets_with_In-Context_ICCV_2025_paper.pdf) · [项目与演示](https://multiverseg.csail.mit.edu/)

**核心价值。** 把同任务中已完成的图像和掩码作为上下文，模型就能在权重固定时利用前面几张的标注习惯。作者在未见任务上达到 Dice 0.90 时，相比交互基线，整批所需模拟点击减少 36%。

![当前图的交互、历史图像与掩码，以及随任务推进变化的点击量](figures/multiverseg-fig1.webp)

原论文图 1，Wong 等。图像取自作者论文。

**读图。** 左图两组输入对应不同时间尺度：点和涂画修正当前图，已确认的图像与掩码帮助后续图。右图横轴是批次中第几张图，纵轴是达到目标 Dice 的点击数。

**组会讨论。** 经审核的一张好样例，能否让新手少改几次同类边界？实验要把首张样例的制作时间算进去。论文使用模拟交互，36% 衡量点击量。

[返回 Week 2 索引](README.md)
