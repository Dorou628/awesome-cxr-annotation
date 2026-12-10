# Binary User Feedback · 哪些信息值得用一道是非题来获取？

Goswami、Chakraborty，WACV，2025。[Active Learning for Image Segmentation with Binary User Feedback](https://openaccess.thecvf.com/content/WACV2025/papers/Goswami_Active_Learning_for_Image_Segmentation_with_Binary_User_Feedback_WACV_2025_paper.pdf)

**核心价值。** 作者先用 500 张有像素标注的图像启动分割器，再从未标图像中选择不确定、内容尽量不重复的“图像–类别”组合，请人回答类别是否出现。答案提供图像级监督，用于更新下一轮分割模型。

![绘制像素标签与回答类别存在性问题的两种任务](figures/binary-feedback-fig1.webp)

原论文图 1，Goswami、Chakraborty。图像取自作者论文。

**读图。** 上下两排使用同一张海滩照片。上排要求画出不同类别的像素，下排只问有没有人、有没有树。表 1 中三个数据集的一道二元题平均用时为 2–4 秒；最终分割质量另用测试集的 mIoU 评估。

**组会讨论。** 如果回答“有人”，模型却没圈出任何人，可再请求位置提示。回答“有”只确认存在性，无法判断已经圈出了几个人或边界是否合格。

[返回 Week 2 索引](README.md)
