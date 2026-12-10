# Binary User Feedback · 哪些信息值得用一道是非题来获取？

Goswami、Chakraborty，WACV，2025。[Active Learning for Image Segmentation with Binary User Feedback](https://openaccess.thecvf.com/content/WACV2025/papers/Goswami_Active_Learning_for_Image_Segmentation_with_Binary_User_Feedback_WACV_2025_paper.pdf)

## 研究问题

如果人工预算只够回答很短的问题，能否靠“这张图里有自行车吗”这样的存在性判断，持续改进一个需要输出像素轮廓的模型？研究难点在于决定哪张图、哪个类别值得问，以及怎样用不含边界的答案学习。

## 方法与流程

1. **先获得分割能力。** 作者对每个数据集先用 500 张像素级标注图训练 DeepLabV3+，其 ResNet-101 骨干经过 ImageNet 预训练。后续回合才改为收集二元反馈。
2. **主动选择问题。** 把一道题定义成一个“图像–类别”组合。算法优先选择模型信心较低的组合，同时减少同一批图像的重复信息，并限制单图题数。公式（4）的作用就是在一个固定预算内选出这批问题。
3. **把答案当作弱监督。** “有”约束模型应在图中找到该类的证据，“没有”则约束其整图预测。答案没有提供具体像素坐标。作者借用图像级标签训练分割器的方法更新权重，再选择下一轮问题，共进行 25 轮。

![绘制像素标签与回答类别存在性问题的两种任务](figures/binary-feedback-fig1.webp)

原论文图 1，Goswami、Chakraborty。图像取自作者论文。

**读图。** 上下两排使用同一张海滩照片。上排要求画出不同类别的像素，下排只问有没有人、有没有树。表 1 中三个数据集的一道二元题平均用时为 2–4 秒；最终分割质量另用测试集的 mIoU 评估。

## 实验结果

表 1 中，Flickr、Cityscapes、PASCAL 各取 10 张图，每图由三名标注者独立完成任务。三个数据集上，**一道存在性问题**平均分别耗时 **2、4、3 秒**。在 Cityscapes 上，完整逐像素标一张图平均 **37.5 分钟**。表 3 的整轮工时是用单项均时乘以标注数量推算的。

表 2 给出了学习效果。25 轮后，PASCAL 上随机选择图像和类别的二元提问（RR）得到 **74.90% mIoU**，本文策略为 **75.96%**，使用像素级标注的 SSAL 为 **76.40%**。相对像素级方法，差距是 **0.44 个百分点**。这一对照衡量模型在测试集上的分割质量；实际交付掩码还要核验边界和漏标。[表 1–3](https://openaccess.thecvf.com/content/WACV2025/papers/Goswami_Active_Learning_for_Image_Segmentation_with_Binary_User_Feedback_WACV_2025_paper.pdf#page=6)

**组会讨论。** 如果回答“有人”，模型却没圈出任何人，可再请求位置提示。回答“有”只确认存在性，无法判断已经圈出了几个人或边界是否合格。

[返回 Week 2 索引](README.md)
