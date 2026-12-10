# Learning What To Ask For When · 先标哪张会改变整批成本吗？

Torpey、Guttag、Wong，CVPR Workshops，2026。[Learning What To Ask For When: Image Ordering for In-Context Interactive Medical Image Segmentation](https://openaccess.thecvf.com/content/CVPR2026W/PHAROS-AIF-MIH/papers/Torpey_Learning_What_To_Ask_For_When_Image_Ordering_for_In-Context_CVPRW_2026_paper.pdf)

**核心价值。** 作者固定 MultiverSeg 与待标图像集合，只改变标注顺序。先标哪张会改变后续可用的示例，所以会影响整批交互量；实验没有找到跨起点稳定胜过随机排列的简单规则。

![不同起点下两类不确定性排序相对随机顺序的表现](figures/image-ordering-fig4.webp)

原论文图 4，Torpey、Guttag、Wong。图像取自作者论文。

**读图。** 先看上排 (a)，它平均了所有起点。再看下排 (b)，它为每种策略事后挑选最佳起点。纵轴小于零代表所需标注更少。下排看起来明显省力，但实际开工时还不知道哪张是最佳起点。

**组会讨论。** 试验选图策略时，应保留随机顺序作对照，并更换起始样例。挑选第一张图所用的人工时间也属于整批标注成本。

[返回 Week 2 索引](README.md)
