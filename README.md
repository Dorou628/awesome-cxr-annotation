# Awesome CXR Annotation

胸部 X 光片（CXR）多类别人机协同标注的论文、数据集与开源工具。收录范围涵盖报告中的征象如何定位到图像、医生如何修正模型候选，以及如何测量漏标、边界误差与读者间差异。气胸提供了一个有像素级参考的单病种案例；CT、内镜和自然图像研究在条目中注明原始模态。

[人机共标](#人机共标) · [胸片多征象定位](#胸片多征象定位) · [交互分割与少样本分割](#交互分割与少样本分割) · [数据集](#数据集) · [标注框架与工具](#标注框架与工具) · [评测与读者一致性](#评测与读者一致性)

初读可从三个问题进入：医生会补上哪些模型漏掉的标注？看 **Filice 等**。怎样把同一张片上的不同描述对应到各自的区域？看 **MS-CXR**。模型已画出一版轮廓后，如何利用下一次点击？看 **RITM**。

## 人机共标

关键词为 *co-labeling*、*human-in-the-loop annotation* 和 *adjudication*。比较这类工作时，值得看作者是否记录了医生主动新增的区域。只统计对已有候选的修改，会漏掉模型从未提出的目标。

- **Crowdsourcing pneumothorax annotations using machine learning annotations on the NIH chest X-ray dataset** — Filice 等，*Journal of Digital Imaging*，2020。模型生成气胸和胸管候选，医生可以修改、删除或新增。在后续 4,355 次检查中，医生手工新增了 170 条气胸标注。这个计数说明了为什么候选接受率无法单独反映标注完整性。[原文与图 1–2](https://pmc.ncbi.nlm.nih.gov/articles/PMC7165201/)
- **Colon-Bench: An Agentic Workflow for Scalable Dense Lesion Annotation in Full-Procedure Colonoscopy Videos** — Hamdi 等，arXiv，2026。作者在完整结肠镜视频中依次提取候选时段、跟踪病灶、验证并交由人工审核，覆盖 14 类病灶。可迁移到静态胸片的是保留候选及其审核来源；跨帧跟踪依赖视频输入。[论文 v3](https://arxiv.org/abs/2603.25645v3) · [评测代码](https://github.com/ajhamdi/colon-bench-eval)

## 胸片多征象定位

同一张胸片上的“这个区域属于哪种征象”“这句报告指向哪里”“哪些像素影响了模型回答”对应三种监督目标。阅读定位结果时，首先看作者用什么作为参考答案。

- **A Structure-Aware Relation Network for Thoracic Diseases Detection and Segmentation** — Lian 等，arXiv，2021。SAR-Net 把解剖位置和疾病间关系引入实例检测与分割，配套 ChestX-Det 提供多类胸片异常的框和轮廓。适合研究同片多种发现及同类多个实例的标注方式。[论文](https://arxiv.org/abs/2104.10326) · [数据与格式](https://github.com/Deepwise-AILab/ChestX-Det-Dataset)
- **Making the Most of Text Semantics to Improve Biomedical Vision–Language Processing** — Boecking 等，ECCV，2022。配套 MS-CXR 将胸片报告中的短语与局部框配对，同一张片中的不同发现可各有一组对应关系。适合评估报告驱动的候选定位，像素边界质量需要另有轮廓参考。[论文](https://doi.org/10.1007/978-3-031-20059-5_1) · [数据说明](https://physionet.org/content/ms-cxr/1.1.0/)
- **Rethinking Visual Attribution for Chest X-ray Reasoning in Large Vision Language Models（MedFocus）** — Xiong 等，arXiv，2026。通过反事实编辑检验改变某个解剖区域是否影响胸片问答模型的输出，再比较归因方法能否找回这份证据。它解释“模型参考了哪里”；病灶轮廓描述“征象延伸到哪里”。[论文](https://arxiv.org/abs/2605.20158) · [项目页](https://gzxiong.github.io/medfocus/) · [代码与数据](https://github.com/gzxiong/medfocus)
- **Pneumothorax detection and segmentation from chest X-ray radiographs using a patch-based fully convolutional encoder-decoder network（P-DeSeRay）** — Dumbrique 等，*Frontiers in Radiology*，2024。以气胸为单类任务，表 4 在同一数据集比较编码器和损失函数，并列报告分割重合度与检测敏感度，可用于分析边界改善是否伴随更多漏检。[论文与表 4](https://www.frontiersin.org/journals/radiology/articles/10.3389/fradi.2024.1424065/full)

## 交互分割与少样本分割

- **Segment anything in medical images（MedSAM）** — Ma 等，*Nature Communications*，2024。原版使用图像和指定目标的框生成掩码，作者发布了预训练权重与框提示推理脚本。比较人工框与检测器预测框的效果，可以分辨初始定位和框内分割各带来多少误差。[论文](https://www.nature.com/articles/s41467-024-44824-z) · [实现与权重](https://github.com/bowang-lab/MedSAM)
- **ScribblePrompt: Fast and Flexible Interactive Segmentation for Any Biomedical Image** — Wong 等，ECCV，2024。支持正负点击、涂划与框，提供轻量 UNet 权重。作者的迭代接口保留上次预测的 logits（阈值化前的分数图）；这关系到能否接续外部工具导出的二值掩码。论文同时报告模拟交互和真人标注实验。[论文](https://arxiv.org/abs/2312.07381) · [推理接口](https://github.com/halleewong/ScribblePrompt)
- **DeepEdit: Deep Editable Learning for Interactive Segmentation of 3D Medical Images** — Diaz-Pinto 等，arXiv，2023。同一网络学习无点击自动分割与有点击修订，训练时从预测错误处模拟用户提示。其三维医学影像实验提供了比较“零点击初稿”和“逐次修正”的方法。[论文](https://arxiv.org/abs/2305.10655) · [作者实现说明](https://github.com/Project-MONAI/MONAILabel/wiki/DeepEdit)
- **Reviving Iterative Training with Mask Guidance for Interactive Segmentation（RITM）** — Sofiiuk 等，arXiv，2021。将前一轮掩码与累积的正负点作为输入，支持从外部粗掩码开始修正。自然图像实验给出了“同一初稿需要几次点击才能达到目标重合度”的比较思路。[论文](https://arxiv.org/abs/2102.06583)
- **From Visual Matching to Textual Conditioning: Cross-Domain Few-Shot Segmentation via Reference Inversion（RI-SAM3）** — Nie 等，arXiv，2026。用少量带掩码的参考图像学习类别的文本条件，再引导冻结的 SAM3 分割其他图像。这里的反馈来自跨图像复用的已标样例，其效果应在新的目标图像上评估。[论文](https://arxiv.org/abs/2611.04084) · [全文](https://arxiv.org/html/2611.04084v1)

## 数据集

| 数据集 | 模态与标注粒度 | 能回答的研究问题 |
| --- | --- | --- |
| **ChestX-Det** | 3,578 张胸片，13 类疾病或异常，实例框和轮廓多边形 | 多种异常共存时，模型能否给出正确类别，并定位到对应实例？[作者仓库](https://github.com/Deepwise-AILab/ChestX-Det-Dataset) |
| **MS-CXR** | 胸片，8 种心肺影像发现，1,162 对短语与区域框 | 同一张片上，不同报告短语能否定位到各自区域？[PhysioNet](https://physionet.org/content/ms-cxr/1.1.0/) |
| **CheXlocalize** | 胸片，10 类观察项。验证集和测试集有像素级参考，测试集另有独立读者组提供的分割和代表点 | 同一类别上，两组放射科医师给出的空间标注有多少差异？[斯坦福数据说明](https://aimi.stanford.edu/datasets/chexlocalize) · [读取代码](https://github.com/rajpurkarlab/cheXlocalize) |
| **SIIM–ACR Pneumothorax Segmentation** | 胸片，气胸区域掩码及阴性样本 | 单病种条件下，可分别分析阳性片的边界误差和阴性片的误提示。[竞赛与数据](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation) |
| **VinDr-CXR** | 胸片，训练集每张片由三位放射科医师独立阅片，含局部发现的框与整片判断 | 可按读者比较同类发现的有无和框位置差异。像素级边界一致性另需轮廓标注。[数据论文](https://doi.org/10.1038/s41597-022-01498-w) · [PhysioNet](https://physionet.org/content/vindr-cxr/1.0.0/) |

## 标注框架与工具

- **BioViL / hi-ml-multimodal** — 微软发布的胸片图文定位示例和权重入口。给定胸片和一条发现描述，计算短语与图像区域的相似度，可在 MS-CXR 的短语与框配对上评价。像素级病灶边界需要独立分割参考。[原论文](https://doi.org/10.1007/978-3-031-20059-5_1) · [作者定位示例](https://github.com/microsoft/hi-ml/tree/main/hi-ml-multimodal/notebooks/phrase_grounding.ipynb)
- **CheXpert / TorchXRayVision** — Irvin 等在 CheXpert 中研究胸片多标签预测和不确定标签。TorchXRayVision 的公开分类权重给出整片征象分数，输出类别依权重而异；区域候选与图像质量需各自的监督。[CheXpert 原论文](https://arxiv.org/abs/1901.07031) · [分类权重与类别映射](https://mlmed.org/torchxrayvision/models.html)

- **MONAI Label: A framework for AI-assisted Interactive Labeling of 3D Medical Images** — Diaz-Pinto 等，arXiv，2022。框架连接影像客户端与推理服务，支持交互修订、保存标注和学习策略。阅读架构时可追踪两种不同尺度的反馈：一次点击更新本例，已保存的多例标注可用于更新模型。[论文](https://arxiv.org/abs/2203.12362) · [官方代码](https://github.com/Project-MONAI/MONAILabel)
- **CVAT** — 通用视觉标注工具。交互分割器根据所接模型接收正负点或框，生成可继续编辑的区域。其界面可用于比较“排除局部像素”和“删除整个候选”各自对应的操作。[官方交互文档](https://docs.cvat.ai/docs/annotation/auto-annotation/ai-tools/)

## 评测与读者一致性

- **Grounding Radiology Reports in 3D Chest CT: Results of the ReXGrounding Challenge** — Baharoon 等，arXiv，2026。给定胸部 CT 和报告发现，参赛系统输出逐项三维掩码。在 50 例 CT 的双读子集中，两组放射科医生之间的命中率为 0.76，Dice 为 0.32。这组结果说明，两组读者可以经常找到同一处发现，同时对它的范围有明显分歧。数字适用于该 CT 子集。[论文与读者对照](https://arxiv.org/abs/2611.23862)
- **Understanding metric-related pitfalls in image analysis validation** — Reinke、Tizabi 等，*Nature Methods*，2024。系统整理图像分析指标与应用目标不匹配时产生的陷阱。对多类标注尤其有用的是先确定统计单位，再选择按病例、实例或像素汇总的指标。[论文](https://doi.org/10.1038/s41592-023-02150-0)

| 评价对象 | 指标与解释 |
| --- | --- |
| 主动提示与漏标 | 保存提示前的独立初标。用人工参考核对补回的同类实例，报告原漏标中被补回的比例，同时报告每片误提示数。 |
| 掩码与交互反馈 | 按类报告初稿 Dice、固定点击次数后的 Dice 和实际编辑耗时。另列候选完全缺失的病例，以免只在已有轮廓上评价修边。 |
| 读者一致性 | 先计双方都找到及仅一方找到的实例，再比较共同命中实例的读者间 Dice。另与独立参考比对，以发现多人沿用同一错误初稿的情形。 |
| 跨病例反馈 | 在同一批留出患者上比较更新前后的模型。通过当前病例的点击得到的改善，只能说明本例的可编辑性。 |

[阅读记录与检索笔记](docs/reading-notes.md)
