# CD-MIM · 将多例标注蒸馏为一对参考图像与掩码

Guoqing Yang、Shishuai Hu、Yong Xia · MICCAI 2026

[Learning Task-Specific Anatomical Priors via Context Distillation for In-Context Medical Image Segmentation](https://papers.miccai.org/miccai-2026/paper/3064_paper.pdf) · [方法](https://papers.miccai.org/miccai-2026/paper/3064_paper.pdf#page=4) · [实验表格](https://papers.miccai.org/miccai-2026/paper/3064_paper.pdf#page=7)

## 研究问题

分割模型一次只能接收一张参考图时，选中的病例可能恰好缺少其他患者常见的形态。CD-MIM 研究如何把多个病例共有的解剖信息压缩到一对可重复使用的图像和掩码中。

## 方法

<a name="图-1-分割模型冻结后梯度更新了什么"></a>

作者冻结分割模型，把**参考图像和参考掩码本身**设为可学习的模板。每轮从已标注病例中留出一张作为待分割图，在另一例图像及其掩码的相同位置嵌入模板，逐渐将模板占比从 25% 提高至 75%。模型预测留出病例的掩码，预测与真实标注之间的误差只用于更新模板。推理时直接使用学到的这一对模板。

[![图 1，上半部分展示模板如何指导分割，下半部分展示真实样本与模板的混合及梯度回传](figures/cd-mim-fig1.png)](https://papers.miccai.org/miccai-2026/paper/3064_paper.pdf#page=4)

*原文图 1。下半部分展示如何用其他病例的分割误差更新模板，上半部分展示推理时的单模板输入。*

## 实验设计

作者在 5 种成像模态、6 个数据集的 7 项任务上评估。每个数据集用 30% 的病例构建上下文，70% 用于测试。三个模型每次均只接收一对参考，对照方法包括随机抽样、按分割表现选图、按相似度检索及选择接近分布均值的样例。

## 主要结果

<a name="表-1-一张模板能胜过检索吗"></a>

[原文表 1](https://papers.miccai.org/miccai-2026/paper/3064_paper.pdf#page=7) 报告的七项任务平均 Dice 如下。

| 分割模型 | 最佳真实样例基线 | CD-MIM | 差值（百分点） |
| --- | ---: | ---: | ---: |
| UniverSeg | 51.15%（Top-K） | **63.64%** | +12.49 |
| Tyche-TS | 68.90%（VPR） | **71.71%** | +2.81 |
| SegGPT | **83.25%**（Top-K） | 81.00% | −2.25 |

<a name="图-2-视盘上的收益能推广到病灶吗"></a>

**模板的收益随模型和目标变化。** 在 UniverSeg 上，视盘分割的 Dice 从相似度检索的 63.10% 提升至 81.76%，但脑肿瘤分割仅为 20.95%，低于 Top-K 的 28.00%。

[![图 2，上排对照初始样例、离群样例和蒸馏模板，下排对照五种方法与真实标注](figures/cd-mim-fig2.png)](https://papers.miccai.org/miccai-2026/paper/3064_paper.pdf#page=8)

*原文图 2。对照初始样例、蒸馏模板与预测轮廓，可观察模板对不同目标的影响。*

## 对我们毕设的启发

[本周实验第 2 节](experiments.md) 将蒸馏思路迁移到 MultiverSeg。在 20 张胸腔积液图上，持续更新模板的第五击 Dice 为 0.4571，低于固定真实样例的 0.6302。下一步可固定真实掩码、只优化参考图像，检验同时更新掩码是否损害了定位信息。

[返回第四周索引](README.md)
