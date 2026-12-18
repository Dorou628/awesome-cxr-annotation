# Awesome 人机协同图像标注

怎样让标注者用有限的时间，交付目标标全、边界准确、口径一致的图像数据？本仓库收录人机共标、主动学习、交互分割和质量审核研究，关注人回答什么问题、何时介入，以及一次纠错怎样帮助下一批标注。胸部 X 光片是首个案例，其中气胸有公开参考掩码可供核验。内镜、道路场景和其他自然图像研究提供了不同的人机分工与评测方法。

[人机共标](#人机共标) · [胸片多征象定位](#胸片多征象定位) · [交互分割与少样本分割](#交互分割与少样本分割) · [数据集](#数据集) · [标注框架与工具](#标注框架与工具) · [评测与读者一致性](#评测与读者一致性)

**按问题阅读。** 想了解怎样以低成本向人提问，可以从 Goswami 等的二元反馈开始。想区分“已画的对不对”和“整张图标全了吗”，看 SAM 3 的数据生产流程。想知道一次修订怎样减少后续图像上的操作，看 MultiverSeg。七篇研究的原图和证据见[第 2 周调研记录](weekly/week2/README.md)。怎样挑选参考样例、预警分割失败、优先返修难例，以及初稿能帮人少点几次，见[第 3 周调研记录](weekly/week3/README.md)。

## 人机共标

关键词为 *co-labeling*、*human-in-the-loop annotation* 和 *adjudication*。比较这类工作时，值得看作者是否记录了医生主动新增的区域。只统计对已有候选的修改，会漏掉模型从未提出的目标。

- **NIH 胸片上的人机共标**（Filice 等，*Journal of Digital Imaging*，2020）。放射科医生先手工标出气胸和胸管，作者用这些标注训练模型，让它给下一批胸片打草稿，再由医生修改、删除或补画。在随后审核的 4,355 次检查中，医生补出了模型遗漏的 170 条气胸标注。 [Crowdsourcing pneumothorax annotations using machine learning annotations on the NIH chest X-ray dataset](https://pmc.ncbi.nlm.nih.gov/articles/PMC7165201/)

- **Colon-Bench**（Hamdi 等，arXiv，2026）。怎样给一整段结肠镜视频标出病灶从何时出现、位于哪里？作者先筛出可疑片段，逐帧跟踪病灶，再用模型核查并由人工审核。最终的基准包含 528 段视频、14 类病灶，以及对应的框、掩码和文字描述。 [Colon-Bench: An Agentic Workflow for Scalable Dense Lesion Annotation in Full-Procedure Colonoscopy Videos](https://arxiv.org/abs/2603.25645v3) · [评测代码](https://github.com/ajhamdi/colon-bench-eval)

- **MUHA**（Sbeyti 等，arXiv，2026）。检测器可以认对物体，却把框画偏。作者用框的颜色提示定位不确定性，让 120 名参与者审核道路图像中的模型候选。提示组平均每张用时从 26.69 秒降至 24.76 秒，框的平均交并比提高了 0.70 个百分点。总体用时差异在单侧检验中显著，在双侧混合效应分析中未达显著。图 4 按图像难度拆开比较，展示提示在哪些审核任务中更有价值。[From Model Uncertainty to Human Attention: Localization-Aware Visual Cues for Scalable Annotation Review](https://arxiv.org/abs/2605.12303) · [审核界面](https://mos-ks.github.io/MUHA/)

- **SAM 3 的概念分割、Agent 与数据引擎**（Carion 等，ICLR，2026）。给定短语或示例框，SAM 3 在图像或视频中分割符合概念的所有实例。对于包含人物关系等条件的描述，Agent 把请求转成短语，再查看编号掩码、选择符合条件的实例。作者把数据生产中的审核拆成两个问题：逐个检查候选是否符合描述、边界是否合格，再回看整图检查同类目标是否标全。人工补回遗漏的掩码，核验后的掩码用于训练下一轮候选模型，人工审核答案也用于训练自动审核器。[SAM 3: Segment Anything with Concepts](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e0982cbc81401df3430ee1ff780dc7a2-Abstract-Conference.html) · [推理架构](weekly/week2/sam3.md#推理架构) · [Agent 与黑伞案例](weekly/week2/sam3.md#sam-3-agent) · [图 5 与数据生产流程](https://arxiv.org/html/2511.16719v2#S4)

  ![SAM 3 图 4：概念检测、视频跟踪及掩码合并](weekly/week2/figures/sam3-fig4.webp)

  *图 4｜SAM 3 的推理架构（Carion 等）。*

  ![SAM 3 Agent 图 27：黑伞原图、编号候选和选错的掩码](weekly/week2/figures/sam3-fig27.webp)

  *图 27｜两把伞都被找到，Agent 最后选错了持伞人对应的伞（Carion 等）。*


- **用是非题训练分割模型**（Goswami、Chakraborty，WACV，2025）。模型先从像素级标注学习分割，再从未标图像中选出自己拿不准、内容又尽量不重复的一批，询问“这张图里有没有自行车？”之类的问题。回答只说明类别是否出现，模型据此更新。在三个自然图像数据集的用户实验中，回答一题平均用时 2–4 秒；作者另用测试集掩码衡量最终分割质量。[Active Learning for Image Segmentation with Binary User Feedback](https://openaccess.thecvf.com/content/WACV2025/papers/Goswami_Active_Learning_for_Image_Segmentation_with_Binary_User_Feedback_WACV_2025_paper.pdf)

## 胸片多征象定位

同一张胸片上的“这个区域属于哪种征象”“这句报告指向哪里”“哪些像素影响了模型回答”对应三种监督目标。阅读定位结果时，首先看作者用什么作为参考答案。

- **SAR-Net**（Lian 等，arXiv，2021）。给定一张胸片，SAR-Net 为每处疑似异常预测类别、位置框和轮廓。它在 Mask R-CNN 判断每个候选时加入三类线索：候选靠近哪个解剖结构、周围肺野是什么样、哪些异常常一起出现。作者在包含 13 类异常的 ChestX-Det 等数据上验证了这些线索能改善基线模型的表现。 [A Structure-Aware Relation Network for Thoracic Diseases Detection and Segmentation](https://arxiv.org/abs/2104.10326) · [数据与格式](https://github.com/Deepwise-AILab/ChestX-Det-Dataset)

- **BioViL 与 MS-CXR**（Boecking 等，ECCV，2022）。作者先让语言模型学习放射科报告的用词和上下文，再用成对的胸片和整份报告训练 BioViL。虽然训练时只对齐整张图和整篇报告，模型也能在图上找出与某条描述相关的区域。作者发布了医生标出的短语与区域框配对数据 MS-CXR，用来检验这种局部定位能力。 [Making the Most of Text Semantics to Improve Biomedical Vision–Language Processing](https://doi.org/10.1007/978-3-031-20059-5_1) · [数据说明](https://physionet.org/content/ms-cxr/1.1.0/)

- **MedFocus**（Xiong 等，arXiv，2026）。胸片问答模型说看到了病变，它给出的热图能指出回答时真正依赖的位置吗？作者改动影像中的局部内容，观察回答是否随之改变，发现常用归因方法经常指错位置。MedFocus 按肺野等解剖区域逐一检验其对回答的影响，在作者的对照中更准确地找到了模型使用的视觉证据。 [Rethinking Visual Attribution for Chest X-ray Reasoning in Large Vision Language Models](https://arxiv.org/abs/2605.20158) · [项目页](https://gzxiong.github.io/medfocus/) · [代码与数据](https://github.com/gzxiong/medfocus)

- **P-DeSeRay**（Dumbrique 等，*Frontiers in Radiology*，2024）。模型把胸片分成小块提取特征，重建气胸的像素轮廓，并判断整片是否存在气胸。作者在 SIIM–ACR 和一家医院的胸片上分别评价了检测与分割；表 4 进一步比较了更换编码器和损失函数后，多少气胸能被检出、轮廓又画得多准。 [Pneumothorax detection and segmentation from chest X-ray radiographs using a patch-based fully convolutional encoder-decoder network](https://www.frontiersin.org/journals/radiology/articles/10.3389/fradi.2024.1424065/full)

- **CF2Seg**（Xi 等，*npj Digital Medicine*，2026）。给定同一张胸片，只提供病名、补上位置短语、或提供完整影像所见，会怎样影响病灶轮廓？作者在编码和解码阶段分别引入所见文本。图 2 显示，CF2Seg 在病灶级任务上随描述变详细而改善，部分基线未呈现同样趋势。训练所用的所见经过检索、生成和人工核验，真实报告的迁移效果需另行考察。[Grounding Radiology Report Findings into Medical Image Segmentation](https://doi.org/10.1038/s41746-026-03051-0) · [作者代码](https://github.com/Merwin520/Report-Guided-Segmentation)

## 交互分割与少样本分割

- **MedSAM**（Ma 等，*Nature Communications*，2024）。使用者在医学图像上框出一个器官或病灶，MedSAM 就预测框内目标的逐像素轮廓。作者用跨模态的医学图像和标注训练模型，并在多种分割任务上与原始 SAM 比较，检验同样给定目标位置时，医学训练能否改善轮廓。 [Segment anything in medical images](https://www.nature.com/articles/s41467-024-44824-z) · [实现与权重](https://github.com/bowang-lab/MedSAM)

- **ScribblePrompt**（Wong 等，ECCV，2024）。医生可以在医学图像上点一下、划几笔或框出目标，模型据此画出轮廓，再随下一次提示修正。作者在训练时模拟这些操作，并请领域专家实际使用工具；在该用户实验中，相比表现次佳的对照方法，标注耗时减少了 28%。 [ScribblePrompt: Fast and Flexible Interactive Segmentation for Any Biomedical Image](https://arxiv.org/abs/2312.07381) · [推理接口](https://github.com/halleewong/ScribblePrompt)

- **DeepEdit**（Diaz-Pinto 等，arXiv，2023）。同一个网络先在三维影像上自动画出器官或病灶，再根据医生点出的漏画和多画位置修改轮廓。训练时，作者让程序在预测错误处模拟点击，使网络同时学会起草和修订，并在前列腺影像及腹部 CT 上验证了这两种用法。 [DeepEdit: Deep Editable Learning for Interactive Segmentation of 3D Medical Images](https://arxiv.org/abs/2305.10655) · [作者实现说明](https://github.com/Project-MONAI/MONAILabel/wiki/DeepEdit)

- **RITM**（Sofiiuk 等，arXiv，2021）。用户点出哪些位置应纳入、哪些应排除，模型把这些点与上一版轮廓一同读入，直接预测新版轮廓。因此既可以从第一个点开始标，也可以接手其他模型画错的掩码。作者在自然图像实验中发现，训练数据的多样性和标注质量会显著影响点击修边的效果。 [Reviving Iterative Training with Mask Guidance for Interactive Segmentation](https://arxiv.org/abs/2102.06583)

- **RI-SAM3**（Nie 等，arXiv，2026）。只给几张已圈出同类目标的参考图，怎样在外观不同的新图上找到它？作者固定 SAM3 的权重，把参考样例的信息学成一组可重复使用的类别提示。之后每张新图都能用同一组提示分割目标，省去逐张与参考图匹配的步骤。 [From Visual Matching to Textual Conditioning: Cross-Domain Few-Shot Segmentation via Reference Inversion](https://arxiv.org/abs/2611.04084) · [全文](https://arxiv.org/html/2611.04084v1)

- **MultiverSeg**（Wong 等，ICCV，2025）。标注者每完成一张图，模型便可把该图和最终掩码作为下一张同任务图像的参考，并继续接受点击或涂画修边。在未见任务上达到 Dice 0.90 时，相比交互分割基线，整批模拟点击数减少 36%，模拟涂画步数减少 25%。这项实验衡量跨图复用样例能省下多少次操作。[MultiverSeg: Scalable Interactive Segmentation of Biomedical Imaging Datasets with In-Context Guidance](https://openaccess.thecvf.com/content/ICCV2025/papers/Wong_MultiverSeg_Scalable_Interactive_Segmentation_of_Biomedical_Imaging_Datasets_with_In-Context_ICCV_2025_paper.pdf) · [项目与代码](https://multiverseg.csail.mit.edu/)

- **Context Matters**（Gehad 等，arXiv，2026）。给 MultiverSeg 只选一张参考图时，按 DINOv3 特征相似度检索比随机抽样在 EchoNet 和 WBC 上的中位 IoU 分别高 0.16 和 0.14。另一项实验用随机配对训练分类器，仅凭查询图与参考图的特征，在生成掩码前预测分割是否会低于任务阈值。[论文](https://arxiv.org/abs/2608.05333) · [四张原图、实验对照与解读](weekly/week3/context-matters.md)

- **Controlled One-Click**（Wang-Chi-Shiun 等，arXiv，2026）。只在目标内点一次，模型怎样利用已标样例画准边界？作者将 100 对训练样例合成一份固定参考，在 MultiverSeg 融合特征后依次调整空间和通道权重。与共用同一参考的基线相比，三项任务的平均 Dice-AUC 提高 0.51–0.85 个百分点。能否减少后续修边仍待验证。[论文](https://arxiv.org/abs/2611.28890) · [三张原图、架构与消融实验](weekly/week3/controlled-one-click.md)

- **Mask to Concept（M2C）**（Zhou 等，MICCAI，2026）。冻结 SAM 3，用少量已标掩码优化共享概念提示。系统结合预测熵和两种提示的分割分歧挑选难例，人工修正后继续更新提示。在 Kvasir-SEG 的 1,000 张图上，达到整批 Dice 90% 所需的模拟人工标注量从只看熵的 345 张降至两项合用的 155 张。[网页全文](https://arxiv.org/html/2606.26711v2) · [代码](https://github.com/Huster-Hq/M2C) · [四张原图与 MultiverSeg 等方法的对比](weekly/week3/mask-to-concept.md)

- **K-Prism**（Guo 等，ICLR，2026）。同一模型可以按已知类别或已标样例画初稿，再接受正负点击修边。在四个外部数据集的交互实验中，达到 Dice 90% 时，MultiverSeg 与 K-Prism 分别平均需要 3.27 和 2.01 次模拟点击。另一个实验固定 K-Prism，比较直接点击与先给初稿再修正的操作成本。[网页全文](https://arxiv.org/html/2509.25594v2) · [九张原图、架构与 MultiverSeg 对照](weekly/week3/k-prism.md)

- **Learning What To Ask For When**（Torpey 等，CVPR Workshops，2026）。如果每张已标图都会成为后续样例，先标哪张会影响整批成本吗？作者固定 MultiverSeg，对相同的十张图更换标注顺序，观察到最终 Dice 和模拟点击数均随顺序变化。将各个起点的结果取平均后，优先处理高不确定性或低不确定性图像均未稳定优于随机排序；事后挑出最佳起点时，两种策略才表现出一致收益。[Learning What To Ask For When: Image Ordering for In-Context Interactive Medical Image Segmentation](https://openaccess.thecvf.com/content/CVPR2026W/PHAROS-AIF-MIH/papers/Torpey_Learning_What_To_Ask_For_When_Image_Ordering_for_In-Context_CVPRW_2026_paper.pdf)

## 数据集

| 数据集 | 模态与标注粒度 | 能回答的研究问题 |
| --- | --- | --- |
| **CheXTemporal**（Prakash 等，arXiv，2026） | 同一患者的既往与当前胸片；金标准包含病变框、跨时间的区域对应关系，以及新发、加重、稳定、好转或消退标签 | 同一种异常可以在一处加重、另一处新发。作者用 Prog-JEPA 分别评估变化分类与变化定位，可据此区分模型是否答对趋势、是否看对部位。[CheXTemporal: A Dataset for Temporally-Grounded Reasoning in Chest Radiography](https://arxiv.org/abs/2605.11304v2) |
| **ChestX-Det** | 3,578 张胸片，13 类疾病或异常，实例框和轮廓多边形 | 多种异常共存时，模型能否给出正确类别，并定位到对应实例？[作者仓库](https://github.com/Deepwise-AILab/ChestX-Det-Dataset) |
| **MS-CXR** | 胸片，8 种心肺影像发现，1,162 对短语与区域框 | 同一张片上，不同报告短语能否定位到各自区域？[PhysioNet](https://physionet.org/content/ms-cxr/1.1.0/) |
| **CheXlocalize** | 胸片，10 类观察项。验证集和测试集有像素级参考，测试集另有独立读者组提供的分割和代表点 | 同一类别上，两组放射科医师给出的空间标注有多少差异？[斯坦福数据说明](https://aimi.stanford.edu/datasets/chexlocalize) · [读取代码](https://github.com/rajpurkarlab/cheXlocalize) |
| **SIIM–ACR Pneumothorax Segmentation** | 胸片，气胸区域掩码及阴性样本 | 单病种条件下，可分别分析阳性片的边界误差和阴性片的误提示。[竞赛与数据](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation) |
| **VinDr-CXR** | 胸片，训练集每张片由三位放射科医师独立阅片，含局部发现的框与整片判断 | 作者保留训练集各位读者的判断，研究者可以在同一张片上比较哪些异常有人发现、有人漏掉，以及不同读者画框的位置有多大差异。[数据论文](https://doi.org/10.1038/s41597-022-01498-w) · [PhysioNet](https://physionet.org/content/vindr-cxr/1.0.0/) |

## 标注框架与工具

**给气胸点一个前景点，再加两个背景点，模型会改掉多少越界？** 在 CVAT 和 Label Studio 中实测同一 SlimSAM，逐步对照两个编辑器里的候选、人工取舍与最终提交，并用公开掩码核验结果。[同一张胸片的 AI 提示、候选与定稿图解](docs/cvat-label-studio-walkthrough.md)

- **BioViL 定位示例**。输入一张胸片和一句影像描述，示例计算这句话与图像各处的相似度，并显示最相符的区域。模型的训练方法和 MS-CXR 评测见上文「胸片多征象定位」。[作者的运行示例](https://github.com/microsoft/hi-ml/tree/main/hi-ml-multimodal/notebooks/phrase_grounding.ipynb)

- **CheXpert**（Irvin 等，AAAI，2019）。作者从胸片报告里提取 14 项影像发现，保留医生写下的“不确定”，并用这些标签训练模型从胸片预测各项发现。对照实验显示，训练时如何处理“不确定”，效果会因征象而异。[CheXpert: A Large Chest Radiograph Dataset with Uncertainty Labels and Expert Comparison](https://arxiv.org/abs/1901.07031)

- **TorchXRayVision**。提供可直接运行的胸片分类模型。输入整张胸片，模型返回所支持征象各自的分数，适合研究整片判读。[分类权重与类别映射](https://mlmed.org/torchxrayvision/models.html)

- **MONAI Label**（Diaz-Pinto 等，arXiv，2022）。作者把分割模型接到医生使用的阅片软件中：模型先画，医生在原图上修正并保存，积累的标注可以用于下一轮训练。框架还支持选择下一例待标影像。作者在两个公开数据集上观察到，使用交互模型能缩短标注时间。 [MONAI Label: A framework for AI-assisted Interactive Labeling of 3D Medical Images](https://arxiv.org/abs/2203.12362) · [官方代码](https://github.com/Project-MONAI/MONAILabel)

- **CVAT** — 通用视觉标注工具。交互分割器根据所接模型接收正负点或框，生成可继续编辑的区域。其界面可用于比较“排除局部像素”和“删除整个候选”各自对应的操作。[官方交互文档](https://docs.cvat.ai/docs/annotation/auto-annotation/ai-tools/)

## 评测与读者一致性

- **ReXGrounding**（Baharoon 等，arXiv，2026）。这项挑战要求模型逐条读取胸部 CT 报告，在三维影像中勾出每条发现对应的区域。作者分别评价是否找对位置和轮廓重合程度，并用 50 例 CT 比较两组医生的标注：命中率为 0.76，衡量体积重合的 Dice 为 0.32。即使找到了同一处异常，医生对范围的判断仍可能相差很大。 [Grounding Radiology Reports in 3D Chest CT: Results of the ReXGrounding Challenge](https://arxiv.org/abs/2611.23862)

- **图像分析评测中的指标陷阱**（Reinke、Tizabi 等，*Nature Methods*，2024）。为什么分割分数很高，模型仍可能漏掉重要目标？作者通过多轮专家讨论，归纳指标选择、计算和汇总时常见的陷阱，并用图例说明。例如，按像素统计重合度时，大病灶可能主导总分；按病灶逐个统计命中，才看得见小病灶漏掉了多少。 [Understanding metric-related pitfalls in image analysis validation](https://doi.org/10.1038/s41592-023-02150-0)

| 评价对象 | 指标与解释 |
| --- | --- |
| 主动提示与漏标 | 保存提示前的独立初标。用人工参考核对补回的同类实例，报告原漏标中被补回的比例，同时报告每片误提示数。 |
| 掩码与交互反馈 | 按类报告初稿 Dice、固定点击次数后的 Dice 和实际编辑耗时。另列候选完全缺失的病例，以免只在已有轮廓上评价修边。 |
| 读者一致性 | 先计双方都找到及仅一方找到的实例，再比较共同命中实例的读者间 Dice。另与独立参考比对，以发现多人沿用同一错误初稿的情形。 |
| 跨病例反馈 | 在同一批留出患者上比较更新前后的模型。通过当前病例的点击得到的改善，只能说明本例的可编辑性。 |
