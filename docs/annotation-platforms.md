# 主流标注平台怎样用 AI 辅助标注？

一张胸片上，模型可能找对了气胸却画过了边界，也可能整处漏掉。前一种情况可以点一下让模型重画，后一种需要有人重新看图、找到病灶。选工具时，可以沿着一批图从生成初稿到复核提交的过程，比较人在哪一步做了判断，以及这次修正怎样用到下一张片。

截至 2026-12-08，选取两份当年视觉标注工具综述共同收录的五个通用平台，再用 3D Slicer + MONAI Label 补充医学影像实例。下表按各平台的官方操作指南整理。[Ultralytics 平台比较](https://www.ultralytics.com/blog/auto-labeling-active-learning-tools) · [Lightly 平台比较](https://www.lightly.ai/blog/data-annotation-tools)

在同一张公开气胸胸片上，我们用 CVAT 和 Label Studio 调用同一 SlimSAM，记录正负点如何改变候选，以及人为何舍弃一次高分建议并转回人工修正。[两个社区版的实际界面、五组提示与定稿核验](cvat-label-studio-walkthrough.md)

## 平台对照

| 平台 | 标注者在图上做什么 | AI 介入后，结果交给谁 |
| --- | --- | --- |
| **CVAT** · 通用视觉 | 可画框、多边形或用画笔涂掩码。使用交互分割器时，在目标内点正点、在越界处点负点，部分模型也接受框提示。 | 标注者检查生成的掩码或多边形并继续编辑。需要质检时，Online / Enterprise 可将验证子集与参考标注比对，审核者在 Review 模式定位冲突。[提示操作图解](https://docs.cvat.ai/docs/annotation/auto-annotation/ai-tools/) · [验证集与复核](https://docs.cvat.ai/docs/qa-analytics/auto-qa/) |
| **Label Studio** · 可配置的多模态标注 | 按任务配置选择整图类别、画框或用画笔画掩码。可把带模型版本的预测复制为可编辑标注，改完后提交，同时保留只读初稿。 | 接入支持交互的 ML 后端后，图上的操作可触发新预测。Enterprise 可用预测分数优先派发不确定样本，并通知已配置训练的后端更新模型。社区版可手动取预测、排序和迭代。[预标注格式](https://labelstud.io/guide/predictions.html) · [交互式后端](https://labelstud.io/guide/ml.html) · [主动学习与版本区别](https://docs.humansignal.com/guide/active_learning.html) |
| **Roboflow Annotate** · 视觉数据集 | Smart Select 可点击目标生成多边形。批量标注时，可按类别写描述、给已审核的例图，让模型生成框、掩码或标签。 | 先在少量图上预览，针对错类和漏检调整描述或阈值，再运行整批。结果进入新的标注任务，审核者逐图检查后加入数据集。[编辑器图例](https://roboflow.com/annotate) · [Auto Label 四步示例](https://roboflow.com/auto-label) |
| **Labelbox** · 多人协作 | 图像编辑器支持框、多边形、掩码及整图分类。标注者可从模型预填的框或掩码开始，修正并提交。 | 可指定一部分图由多人分别标注，按一致性分数找出分歧，再由审核者选择采用哪一份。这个分数来自标注者之间的比较。[图像编辑器](https://docs.labelbox.com/horizon/guides/image-editor) · [预标注示例](https://labelbox.com/guides/how-to-pre-label-images-using-model-assisted-labeling-in-your-annotation-project/) · [共识复核](https://docs.labelbox.com/horizon/guides/consensus) |
| **Encord** · 图像与序列 | 单张图上可点选实例，用增减点修正区域。也可输入类别名一次提出多个对象，以框、多边形或像素掩码保存。 | 同类候选成批出现时，标注者可逐个删除误报后确认。多人项目还可按阶段限定专家能编辑哪些类别，该功能在 2026 年 10 月以 beta 发布。[单对象与整类操作图解](https://docs.encord.com/platform-documentation/Annotate/automated-labeling/annotate-sam) · [分阶段审核说明](https://encord.com/blog/encord-product-updates-october-2026/) |
| **3D Slicer + MONAI Label** · 医学影像 | 在放射影像示例中，点 *Next Sample* 取得病例和 DeepEdit 初稿，用前景点、背景点修正分割，满意后点 *Submit Label*。 | 修订结果回到服务端，可作为下一轮训练数据。放射影像示例也可配置按模型不确定性选例。官方教程演示三维影像，二维胸片需要另选合适的模型。[3D Slicer 操作图解](https://monai.readthedocs.io/projects/label/en/latest/quickstart.html) · [放射影像模型与选例配置](https://github.com/Project-MONAI/MONAILabel/blob/main/sample-apps/radiology/README.md) |

## 从平台操作提炼的五种 AI 闭环

| 要减少的工作 | 平台做法 | 胸片上怎样验证 |
| --- | --- | --- |
| **逐像素描边** | CVAT 和 MONAI Label 把正负点反馈给交互模型，标注者看到新轮廓后决定继续点、手工修边或提交。 | 给两组同一版越界掩码，比较画笔修边和点击修边。记录达到同一质量要求所需的时间，计入每次点击后的等待。 |
| **从空白图起稿** | Label Studio、Labelbox 允许人修订模型初稿。Roboflow 还把类别描述与已审核例图用作提示，可先预览、改提示，再处理整批。 | 用少量开发病例确定提示，在另一批片上记录直接接受、修正、删除和从零补画的实例数。若一类候选总要重画，把返工也计入这批片的成本。 |
| **在已有把握的病例上重复投入** | Label Studio 和 MONAI Label 可利用模型的不确定性选下一例。人工标注返回后，可更新模型并重新给未标病例排序。 | 在相同人工时间预算下比较按分数选例和随机选例。两组均在同一批留出患者上评估漏检和轮廓质量，检查高置信度误判。 |
| **逐张寻找需复核的问题** | CVAT 在有参考标注的子集上标出冲突，Labelbox 用多人标注的分歧筛出待查项。审核者据此定位返工，Encord 还可按类别分配专家。 | 让读者先独立标出征象，再查看分歧。分别统计一人漏掉的病灶和双方都找到但轮廓不同的病灶。抽查一致病例，以发现共同沿用的错误初稿。 |
| **在下一批重复修同一种错误** | Roboflow 可把已审核样例放进下一批提示。MONAI Label 可用修订后的标签微调模型。两者都要在新病例上再次查看初稿。 | 保存初稿、定稿、错误类型以及提示或模型版本。每次只改示例或模型其中一项，在相同留出病例上比较每片编辑时间、误报和漏标。 |

## 一次可复用的胸片走查

选一组有像素参考的公开胸片，包含阳性片与阴性片。在同一输入上准备正确候选、边界越界、整处误报和完全漏标四种情况。做平台对照时，固定病例、类别定义和候选，轮换平台顺序。可以先用 CVAT 和 Label Studio 比较同一份初稿怎样变成定稿。[SIIM–ACR 气胸数据](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation)

1. **打开图像到提交定稿，全程计时。** 记录平台版本、提示出现时机、实际点击或画笔操作、推理等待，以及复核退回后新增的人工时间。
2. **保存原图、初稿和定稿的对应关系。** 标注者应能保留正确实例、修正越界、删除误报，也能在没有候选的位置新建掩码。另记经查看后确认阴性的图。
3. **同时报告时间和质量。** 按病例汇总总耗时，按病灶统计最终漏标、误标，对匹配到的病灶计算 Dice。只有在预先约定的质量要求下，才能据此判断哪种流程省时。[仓库中的评测与读者一致性](../README.md#评测与读者一致性)
