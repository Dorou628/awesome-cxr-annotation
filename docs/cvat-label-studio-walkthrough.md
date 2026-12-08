# 同一张气胸胸片，CVAT 和 Label Studio 怎样用 AI 修标？

在 **CVAT Community 2.84.0** 和 **Label Studio Community 1.23.2** 中接入同一个 SlimSAM，给同一处气胸加前景点、再在越界处加背景点。两端都能让模型重画。这个病例里，负点缩小了候选，但剩下的范围仍远大于病灶，最终两端都舍弃了建议，人工完成修边和补标。

## 共同初稿里有三个问题

输入是 SIIM–ACR 的公开胸片 `0_test_1_.png`，1024 × 1024。下文方位按屏幕描述。**右上 A** 有气胸，但初稿一个顶点向左多伸了 35 像素。**右下 B** 是细长的第二处气胸，初稿整处漏掉。**左上 C** 是多加的六边形。两端均导入这份人为设错的多边形初稿。SlimSAM 在随后收到点提示时才运行。[胸片及配对掩码来源](https://www.kaggle.com/datasets/vbookshelf/pneumothorax-chest-xray-images-and-masks) · [SIIM–ACR 原竞赛](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation)

| CVAT · 作业中的两个对象 | Label Studio · 从同一预测复制出的两个区域 |
| --- | --- |
| ![CVAT 共同初稿，左上有六边形，右上有越界多边形](images/cvat-label-studio/cv-01.png) | ![Label Studio 共同初稿，右下还没有标注](images/cvat-label-studio/ls-01.png) |

## 右上 A：一次前景提示，两次排除提示

| 实际交互 | CVAT | Label Studio |
| --- | --- | --- |
| **指出目标** | 在 **AI assistance → Prompting** 选择 SlimSAM 和气胸类别，为 A 添加前景点。模型在画布上显示候选，原来的两个对象仍在列表中。 | 打开 **Auto-Annotation**，暂时隐藏初稿以便在其覆盖处落点，用智能关键点指出 A。关闭自动接受后，模型返回一项待审建议。 |
| 只给前景点 | ![CVAT 在 A 内有一个前景点，候选却一直延伸到躯干边缘](images/cvat-label-studio/cv-positive.webp) | ![Label Studio 的蓝绿色候选覆盖大部分画面，底部显示待审建议](images/cvat-label-studio/ls-positive.webp) |
| **排除越界** | 先在画面中央加背景点，再在 A 下缘外加一个。画布保留前面的点，模型用累计提示重算；预览在胸片中央出现缺口。 | 同样追加两个负关键点。编辑器发出包含既有提示的新请求，并刷新待审建议。临时提示可以出现在 Regions 中，因此列表项数不能直接当成最终病灶数。 |
| 加入第一个背景点后 | ![CVAT 在中央落下背景点后的预览](images/cvat-label-studio/cv-negative.webp) | ![Label Studio 对一个前景点和一个背景点的响应](images/cvat-label-studio/ls-negative.webp) |
| 加入两个背景点后 | ![CVAT 正负点与刷新后的预览，剩余范围仍远超过右上病灶](images/cvat-label-studio/cv-edge.webp) | ![Label Studio 刷新后的整幅建议，中央一部分已排除](images/cvat-label-studio/ls-edge.webp) |

**这里的负点会触发整张候选掩码重算。** 编辑器没有把初稿 A 的多边形作为模型输入。保留旧轮廓、试算新候选，随后由人决定采用哪一个。对左上 C 这样的整处误报，直接删除对象就够了。[CVAT 提示与候选操作](https://docs.cvat.ai/docs/annotation/auto-annotation/ai-tools/) · [Label Studio 的智能提示与建议确认](https://labelstud.io/guide/ml_tutorials/segment_anything_model)

## 右下 B：没有候选时，谁先发现漏标？

本次操作者事先知道 B 的位置，另起一轮，在细长区域内给一个前景点。模型把几乎整张胸片都圈了进去。在点的左右各加一个背景点，仍有超过 85 万个像素被选中。下图用平台返回的掩码叠加到原图；左图是配对参考，后两图绿色点为前景提示，红色点为背景提示。

![漏标 B 的公开参考、单点候选和追加两个负点后的候选，同一缩放比例](images/cvat-label-studio/b-prompts.webp)

为了区分界面点击的像素取整和模型本身的差异，又通过**两个平台各自的交互接口**重放了下表中的整数坐标。五组输出在解码为 1024 × 1024 二值图后，**两端逐像素相同**。模型分数是它自己估计的 IoU，实测 Dice 是候选与对应单处参考掩码的重合度。A 的参考面积为 13,565 像素，B 为 5,083 像素。

| 目标 | 送入模型的累计提示（原图像素） | 候选面积（像素） | 模型分数 | 对该处参考的 Dice |
| --- | --- | ---: | ---: | ---: |
| A | 正 (735, 230) | 890,807 | 0.907 | 0.0300 |
| A | 前一组 + 负 (500, 500) | 771,563 | 0.906 | 0.0345 |
| A | 前一组 + 负 (710, 300) | 716,235 | 0.860 | 0.0366 |
| B | 正 (848, 765) | 901,831 | 0.962 | 0.0112 |
| B | 前一组 + 负 (788, 750)、(905, 745) | 858,570 | 0.878 | 0.0118 |

B 的单点候选覆盖了参考里的全部 5,083 个像素，也多选了 896,748 个像素。尽管模型给出 0.962 分，这项建议仍需舍弃。对胸片工具而言，检验“能否找出没有候选的病灶”和检验“已指明病灶后能否画好”需要分别设计任务。

## 两端怎样收尾

| 步骤 | CVAT | Label Studio |
| --- | --- | --- |
| 删除整处误报 C | 从作业移除左上对象，保留右上原对象。 | 从工作副本移除左上区域，原预测仍可回查。 |
| 删除后 | ![CVAT 侧栏只剩右上 A](images/cvat-label-studio/cv-02.png) | ![Label Studio 只保留右上 A，左上 C 已移除](images/cvat-label-studio/ls-02.png) |
| 补上 B | 舍弃越界候选，沿预先给定的参考顶点补成独立多边形，对象编号为 3。 | 用相同的 13 个顶点新增 B，作为独立气胸区域。 |
| 补标后 | ![CVAT 右下出现独立细长对象](images/cvat-label-studio/cv-03.png) | ![Label Studio 新增右下 B](images/cvat-label-studio/ls-03.png) |
| 收回 A 的边界 | 保留对象 1，将原多边形突出顶点从 (615, 233) 收回至 (650, 233) 附近。 | 在可编辑标注里修正同一顶点，保留原预测用于前后对照。 |
| 修边后 | ![CVAT 选中右上 A，修正后的顶点可见](images/cvat-label-studio/cv-04.png) | ![Label Studio 的右上边界已收回](images/cvat-label-studio/ls-04.png) |
| 复核、提交 | 逐处核对 A、B 及已删除的 C。保存并完成 Job 2，服务端读回两个多边形，作业状态为 `completed`。 | 核对两个区域后提交；重新打开 Task 4，服务端读回 Annotation 2 及其两个多边形。 |
| 复核时 | ![CVAT 核对画布中的第二处病灶与对象列表](images/cvat-label-studio/cv-05.png) | ![Label Studio 核对两个气胸区域，准备提交](images/cvat-label-studio/ls-05.png) |
| 提交凭据 | ![CVAT 任务详情显示 Job 2 已完成](images/cvat-label-studio/cv-06.png) | ![Label Studio 重开任务后显示人工定稿及原预测](images/cvat-label-studio/ls-06.png) |

在原图网格上对最终多边形的顶点四舍五入、填充并求并集，与整张公开掩码相比，共同初稿 Dice 为 **0.7543**，CVAT 人工定稿为 **0.9774**，Label Studio 人工定稿为 **0.9761**。这些高分来自已知目标顶点的人工纠正。单病例、同一操作者自查的设计，只能验证交互和提交路径；医生在未知病例上发现漏标、判读边界和独立复核的效率还需另测。

## 两种 AI 接口怎样工作

| | CVAT | Label Studio |
| --- | --- | --- |
| 平台交给模型什么 | 在作业中选择分割器和类别，平台按任务、帧取得图像，发送 `pos_points` 和 `neg_points`。 | 项目标签配置把智能关键点绑定到图像。交互接口把任务和 `context.result` 发往 ML backend；适配器把百分比坐标换回原图像素，并读取点的正负属性。 |
| 模型怎样回到画布 | 本次适配器返回 `shapes` 中的 `mask`、游程长度和包围框；前端从掩码计算显示轮廓。完成交互可以将候选变为新的作业对象。 | 适配器返回带类别的 `brushlabels` 和 Label Studio 的 RLE。编辑器把它显示为可接受或舍弃的建议。项目里的原预测、交互建议和提交标注各有用途。 |
| 本例中人的决定 | 是否把预览写成新对象，以及旧对象是否应保留。对象保存后还要核对作业状态。 | 何时接受建议，以及哪些区域留在提交标注中。保留的原预测可用于回看人工改动。 |

两端通过本机自建适配器调用同一份 **SlimSAM-77-uniform 量化 ONNX 权重**。CVAT 端对接兼容 Nuclio 的函数发现和调用接口，Label Studio 端对接 ML backend 的预测接口。图像嵌入在本机 CPU 缓存，每轮根据累计点提示解码，从三个候选中取模型估计 IoU 最高者。参考掩码用于预设这个已知目标的任务和事后评价，推理只读取胸片和提示。本次覆盖人工反馈后重新推理与提交，未开展模型再训练。[SlimSAM 模型卡与选掩码示例](https://huggingface.co/Xenova/slimsam-77-uniform) · [CVAT 2.84.0 调用与掩码适配](https://github.com/cvat-ai/cvat/blob/v2.84.0/cvat-core/src/lambda-manager.ts) · [CVAT 前端处理模型结果](https://github.com/cvat-ai/cvat/blob/v2.84.0/cvat-ui/src/components/annotation-page/standard-workspace/controls-side-bar/tools-control.tsx) · [Label Studio 官方 SAM 后端示例](https://github.com/HumanSignal/label-studio-ml-backend/blob/master/label_studio_ml/examples/segment_anything_model/model.py)
