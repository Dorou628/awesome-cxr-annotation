# Learning What To Ask For When · 先标哪张会改变整批成本吗？

Torpey、Guttag、Wong，CVPR Workshops，2026。[Learning What To Ask For When: Image Ordering for In-Context Interactive Medical Image Segmentation](https://openaccess.thecvf.com/content/CVPR2026W/PHAROS-AIF-MIH/papers/Torpey_Learning_What_To_Ask_For_When_Image_Ordering_for_In-Context_CVPRW_2026_paper.pdf)

## 研究问题

MultiverSeg 会用先前完成的图指导后续分割。这带来两个不同的问题：同一批图换个顺序，工作量能差多少？开工之前，能否用模型的不确定性挑到一个真正省力的顺序？

## 方法与流程

1. **固定条件，只换顺序。** 在模型训练时未见的 10 个医学数据集上，每个子集抽 10 张，为同一子集生成 100 种随机排列。程序参照标准掩码，在预测错得最明显的连通区域模拟正点或负点。
2. **区分顺序和错误累积。** 单图点击预算设为 5 或 20 次，完成后分别将预测掩码或标准掩码加入上下文。后者是理想对照，可检验前一张残留的错误会给后面增加多少负担。作者分别计算最终 Dice，以及达到任务质量目标前的点击数；达不到时按预算上限计。
3. **检验可用的选图规则。** 每完成一张，重新估计待标图的不确定性，下一张选最不确定的或最确定的。把两种策略与随机顺序比较，并轮换第一张图。

![不同起点下两类不确定性排序相对随机顺序的表现](figures/image-ordering-fig4.webp)

原论文图 4，Torpey、Guttag、Wong。图像取自作者论文。

**读图。** 先看上排 (a)，它平均了所有起点。再看下排 (b)，它为每种策略事后挑选最佳起点。纵轴小于零代表所需标注更少。下排看起来明显省力，但实际开工时还不知道哪张是最佳起点。

## 实验结果

以 HipXRay 的 **5 次点击、预测掩码入库**为例，在同一批图的 100 种排列里，事后最好与最差顺序的平均差距是 **1.09 次点击/张**（表 1），最终质量相差 **3.76 个 Dice 百分点**（表 2）。这个极差说明值得研究顺序，并不代表某个策略能预先兑现这么多收益。

图 4 把可部署的结果与事后选择区分开：轮流使用不同起点并取平均时，先难或先易均未稳定优于随机；事后挑选最佳起点时才看出较一致的优势。这项结果来自模拟点击。[表 1–2](https://openaccess.thecvf.com/content/CVPR2026W/PHAROS-AIF-MIH/papers/Torpey_Learning_What_To_Ask_For_When_Image_Ordering_for_In-Context_CVPRW_2026_paper.pdf#page=4)

**组会讨论。** 试验选图策略时，应保留随机顺序作对照，并更换起始样例。挑选第一张图所用的人工时间也属于整批标注成本。

[返回 Week 2 索引](README.md)
