# 阅读与组会笔记（2026 年 12 月调研记录）

此页保留当时的阅读进度、检索式与组会草案。[返回学术索引](../README.md)

这份清单服务于「AI 辅助医学图像分割掩码标注工具」本科毕业设计。首期面向二维胸部 X 光片（CXR）。标注者可以从模型建议开始，也可以自行点击、框选或补画，最终按类别导出经人工审核的掩码。

**毕设范围与当前样例。** 总目标是开发支持多类别的人机协同医学影像分割标注工具。导师展示的眼底项目提供了交互参照：医生先读整片，按组回答征象，需要定位时再查看并修订对应区域。讨论中先落地的模态是二维胸部 X 光片。当前选用有人工参考掩码的气胸样例验证这套流程，后续类别取决于课题组已有候选及人工标注。三维胸部 CT 是 ReXGrounding 的研究场景。

资源范围已确认为公开数据集。ChestX-Det 提供多类别实例标注，实验候选由本机模型对留出片推理得到。每个类别独立保留模型建议、医生判断和最终区域。

[组会前怎么读](#组会前怎么读) · [导师推荐论文](#导师推荐论文) · [标注工具](#标注工具) · [胸片数据集](#胸片数据集) · [评测方法](#评测方法) · [其他资料](#其他资料) · [周五汇报](#周五汇报)

检索词：`co-labeling`、`interactive segmentation`、`annotation tool`、`chest X-ray grounding`、`human-in-the-loop annotation`、`inter-reader agreement`。

### 用导师的三个关键词找证据

分别检索工作流程、交互算法与软件实现。下面是可直接在 PubMed 使用的检索式；结果少时先去掉病种限制，再将跨模态证据标为“方法迁移”。

| 想回答的问题 | PubMed 检索式 | 首篇读哪里、提取什么 |
|---|---|---|
| **co-labeling**：模型提议后，谁能改、补、裁决？ | `pneumothorax AND (radiograph* OR "chest X-ray") AND ("co-labeling" OR "machine learning annotations" OR "AI-assisted annotation" OR "human-in-the-loop")` | NIH 气胸标注论文 Methods、图 1–2、Results。记录提案来源、医生允许的动作、独立复核流程、漏标或误报实例。另加 `adjudication` 或 `interobserver agreement` 可专查多读者分歧。[研究全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC7165201/) |
| **interactive segmentation**：医生给什么提示，模型如何重算？ | `"interactive segmentation" AND (click* OR scribble* OR "mask refinement") AND (medical OR radiograph*)` | DeepEdit 的训练策略、RITM 的 mask guidance。记录输入是图像、正负点还是还包含上一版掩码，是否支持外部初稿，以及数据模态、每次点击后的质量和耗时。[DeepEdit](https://arxiv.org/abs/2305.10655) · [RITM](https://arxiv.org/abs/2102.06583) |
| **annotation tool**：已有系统怎样把模型、医生和反馈串起来？ | `("annotation tool" OR "annotation platform" OR "interactive labeling") AND ("medical image" OR radiology OR segmentation)` | MONAI Label 框架论文与官方代码。画出客户端发请求、服务端推理、人工修正入库的流程，标明哪些有现成接口，哪些需要自行实现。[框架论文](https://arxiv.org/abs/2203.12362) · [官方代码](https://github.com/Project-MONAI/MONAILabel) |

**检索顺序。** 第一轮分别用上面三条搜；第二轮给交互算法检索式加上 `AND pneumothorax` 寻找直接证据；第三轮从高相关原论文追查引用和后续引用。气胸自动初稿另用 `pneumothorax AND segmentation AND ("U-Net" OR ResNet)`。优先收录交代数据、比较对象和评价方法的原始研究。每条笔记记下论文链接、图表位置、指标定义、能支持的选择，以及需要本机实验验证的假设。[气胸编码器比较，表 4](https://www.frontiersin.org/journals/radiology/articles/10.3389/fradi.2024.1424065/full)

## 论文阅读记录

| 阅读进度 | 论文 | 带回毕设的决定 |
| --- | --- | --- |
| 已读 · 导师推荐 | ReXGrounding、Colon-Bench、MedFocus、RI-SAM3 | 依次对应漏标与读者差异、候选审核、区分归因热区与分割目标、用已审核样例辅助新图分割。逐篇出处见下方[导师推荐论文](#导师推荐论文)。 |
| 已读 · 系统框架 | [MONAI Label](https://arxiv.org/abs/2203.12362) | 分开组织模型推理、单例人工修订和跨病例学习。多类别共用审核流程，各类别可接不同模型。 |
| 已读 · 胸片人机共标 | [NIH 气胸胸片标注研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC7165201/) | 保留确认、修改、删除、人工新增和专家复核记录。本文支持审核流程设计，分割网络选型另做对照。 |
| 选型时查阅 | [P-DeSeRay](https://www.frontiersin.org/journals/radiology/articles/10.3389/fradi.2024.1424065/full)、[DeepEdit](https://arxiv.org/abs/2305.10655)、[RITM](https://arxiv.org/abs/2102.06583) | 分别用于设计气胸自动初稿的比较、研究正负点修边、评估接收外部粗掩码的修订方法。 |

## 组会前怎么读

| 顺序 | 带着什么问题读 | 读完留下一件什么东西 |
| --- | --- | --- |
| 1 · MONAI Label | 看系统架构和交互标注流程。用户补一个点、保存一次修正、用多例修正更新模型，分别改变什么？ | 画一张单病例流程图，把“这张片的掩码变了”和“下一批片用的模型变了”标在各自发生的位置。 [论文](https://arxiv.org/abs/2203.12362) |
| 2 · ReXGrounding（导师推荐） | 看任务定义、评测和读者间对照。两个人都找到同一处病灶，为什么 Dice 仍可能很低？ | 画出“漏掉第二处病灶”和“找到同一处但边界不同”两个示意例，各配一个指标。 [论文](https://arxiv.org/abs/2611.23862) |
| 按需查 · CheXlocalize | 查看胸片上有哪些目标、怎样记录轮廓，以及参考标注与人类基准如何取得。 | 带一个可选病种去组会，说明需要哪些同片同类的标注才能比较分歧。 [数据说明](https://aimi.stanford.edu/datasets/chexlocalize) |

## 导师推荐论文

| 论文与出处 | 作者研究了什么 | 我能借鉴什么 |
| --- | --- | --- |
| **ReXGrounding** · *Grounding Radiology Reports in 3D Chest CT: Results of the ReXGrounding Challenge*（2026） | 给定胸部 CT 和报告中的发现，为每条发现生成三维掩码。作者同时报告命中率、Dice 和实例级指标，并在子集上比较两组放射科医生的标注。 | **优先读评测。** 胸片上同一句发现可能对应多处异常。界面应允许一句话关联多个候选，实验分别检查“找到了几处”和“每处边界画得怎样”。文中的 CT 数值只用于理解指标。 [论文](https://arxiv.org/abs/2611.23862) |
| **Colon-Bench** · *An Agentic Workflow for Scalable Dense Lesion Annotation in Full-Procedure Colonoscopy Videos*（2026） | 在完整结肠镜视频中串联候选提取、跨帧跟踪、AI 验证和人工审核。配套仓库提供可视化和基准评测代码。 | **优先读人工审核流程。** 在胸片上保留候选原稿、审核动作与最终掩码。把“驳回误报”“修正边界”“补画遗漏”分开，后续才能从反馈中挑出可用于学习的样本。 [论文 v3](https://arxiv.org/abs/2603.25645v3) · [评测代码](https://github.com/ajhamdi/colon-bench-eval) |
| **MedFocus** · *Rethinking Visual Attribution for Chest X-ray Reasoning in Large Vision Language Models*（2026） | 用反事实编辑检验胸片问答模型依赖哪些视觉区域，并估计不同解剖概念对输出的影响。 | **借鉴证据展示。** 若接入归因图，可把它作为“建议查看这里”的独立图层；计算边界质量时使用人工参考掩码。两种图层各有清楚的来源和用途。 [论文](https://arxiv.org/abs/2605.20158) · [代码与数据入口](https://github.com/gzxiong/medfocus) · [项目页](https://gzxiong.github.io/medfocus/) |
| **RI-SAM3** · *From Visual Matching to Textual Conditioning: Cross-Domain Few-Shot Segmentation via Reference Inversion*（2026） | 用少量已标参考样例学习类别条件，在冻结 SAM3 主体的情况下分割新图像。 | **作为反馈学习的备选。** 等同类修正掩码积累后，对比“只给类别名”和“加入审核过的同类样例”在新患者上的初稿质量。该论文研究跨域少样本分割，在胸片上的收益需要另测。 [论文](https://arxiv.org/abs/2611.04084) · [全文](https://arxiv.org/html/2611.04084v1) |

## 标注工具

| 工具 | 值得观察的操作 | 我的原型可以怎样用 |
| --- | --- | --- |
| **CVAT** · 通用标注工具 | 依模型能力，可用正负点或框提示生成掩码，再编辑结果。 | 用一例边界越界的胸片做操作走查，记录从框选、补负点、擦除到提交需要几步。原型中让“负点排除局部”和“驳回整个候选”有不同的操作与日志。 [官方交互说明](https://docs.cvat.ai/docs/annotation/auto-annotation/ai-tools/) |
| **MONAI Label / DeepEdit** · 医学交互标注框架 | 支持模型推理、用户点击修正和基于已标数据的学习；其主动学习策略还涉及选择下一例待标影像。 | 借鉴推理、保存修正、更新模型三个环节。首版优先做**当前片内**的漏标提醒，并单独记录用户是否补回该处；若以后加入“下一例标哪张”，另行评估选片收益。 [框架论文](https://arxiv.org/abs/2203.12362) · [代码](https://github.com/Project-MONAI/MONAILabel) · [DeepEdit](https://github.com/Project-MONAI/MONAILabel/wiki/DeepEdit) |

## 胸片数据集

首次取样优先从 ChestX-Det 筛选有多个带轮廓实例的胸片。报告定位另用 MS-CXR 的短语和框。**伪掩码可作为待修初稿；评估准确性时需要独立人工参考。** 以下公开资源按用途选择，仓库收录出处与标注说明，使用影像时以各数据源的访问条件为准。

| 数据集 | 可用标注 | 我能借鉴什么 |
| --- | --- | --- |
| **ChestX-Det** | 胸片多类别实例标注；作者的 JSON 提供类别、框坐标和轮廓多边形。 | **优先验证多类别编辑。** 从一张含多个实例的片子开始，把轮廓栅格化为掩码，修一处边界后导出再叠回原图，检查类别、实例和原图坐标是否保留。 [作者仓库与格式](https://github.com/Deepwise-AILab/ChestX-Det-Dataset) · [论文](https://arxiv.org/abs/2104.10326) |
| **CheXlocalize** | 在 CheXpert 胸片上标注十类观察项，提供像素级参考；测试集还有另一组放射科医师制作的人类基准标注和代表点。 | **优先研究同类分歧。** 按图像和类别配对参考掩码与人类基准，叠加看分歧在病灶有无还是轮廓。先核查下载文件的标注粒度。历史掩码可展示已有分歧，工具是否能改善分歧需另做使用前后对照。 [斯坦福数据说明](https://aimi.stanford.edu/datasets/chexlocalize) · [文件与读取代码](https://github.com/rajpurkarlab/cheXlocalize) |
| **SIIM–ACR Pneumothorax Segmentation** | 针对胸片气胸的分割任务，包含阳性区域和无气胸样例。 | **单病种备选。** 用阳性片观察边界修正，用阴性片统计每片误提醒数。它适合把一个类别跑通，多类别能力仍用 ChestX-Det 验证。 [竞赛入口](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation) |

## 评测方法

**建议对照。** A 为纯手工，B 为固定 AI 初稿加人工编辑，C 为 B 加片内漏标提示。测提示作用时 B、C 使用同一版本的候选模型和标注规范。另在固定辅助模式下比较有无同类规范卡与边界示例，检验一致性设计。病例按患者划分并平衡难度，轮换模式和顺序；每种一致性条件下，至少两人独立标同一组片，提交前互不可见。

| 要回答的问题 | 怎样测 | 怎样用结果改工具 |
| --- | --- | --- |
| **编辑是否更省力、易用？** | 每片从打开到提交计时，记录点击数、笔刷修正数、独立完成率及卡住的位置。按模式报告中位耗时和四分位距。 | 查最慢的几例。如果修一张差初稿比重画更久，就提供清空并手画的入口，再测同类任务。 |
| **主动提示能否补漏？** | 提示前保存标注快照。与独立参考按同类实例一对一匹配，预先约定重叠判据。补回率＝提示后补回的原漏标目标数／提示前漏标目标数。并列报告每片无效提醒数及最终仍漏的目标数。 | 查看误提醒负担和候选池完全漏掉的病灶。前者用于调阈值，后者用于决定是否更换候选生成方法。没有初始漏标的病例单列。 |
| **最终掩码画得准吗？** | 对同类别掩码计算 Dice＝2×交集面积／两掩码面积之和。参考阳性而预测为空记 0；参考阴性片另报假阳性。按类别分别报告初稿和人工修正后的结果。 | 找出“候选已命中但边界仍差”的类别，优先补边界示例或调整点选修正。指标选择可参考 [医学影像评测陷阱综述](https://arxiv.org/abs/2302.01790)。 |
| **不同人标同一类别是否更一致？** | 先列双方都标到、只有一方标到的实例数，再对双方都标到的目标计算标注者间 Dice。同时报告各自对独立参考的 Dice。 | 如果人和人画得更像，但对参考的质量下降，检查两人是否沿用了同一个错误初稿。只用学生试标时，结论限定为试用者一致性。 [ReXGrounding 的读者对照](https://arxiv.org/abs/2611.23862) · [CheXlocalize 人类基准](https://aimi.stanford.edu/datasets/chexlocalize) |
| **反馈能否改善后续病例？** | 保存候选版本、审核动作和修改前后掩码。仅用开发病例反馈更新排序或微调分割，在同一批留出的新患者上比较更新前后。 | 若改排序，就比较相同提醒次数下补回多少目标；若改分割，就比较初稿 Dice 和人工修正耗时。指标下降也保留，回看哪些反馈被错误解释。 |

## 其他资料

- **awesome-rsi** 提供按主题维护文献、项目与基准的目录范例。本清单沿用“资料入口＋一句贡献＋本题用途”的整理方式，后续新增条目时补上实际试用结果。 [示例仓库](https://github.com/lobehub/awesome-rsi)
- **OpenEye review · 眼底标注交互参考。** 截图可见两个入口（Grade photos、Outline signs）。分级页先询问照片是否可判读，允许对体征回答“不确定”或“无法判读”，选 Yes 后可以在原图上点选或拖框定位。按提供的页面说明，候选区域来自预先计算的评分图，预览版未提供实时一致性警告。手动描画与掩码下载来自页面说明，尚未实测。 [演示入口](https://claude.ai/artifact/R5v7u1zBauST49CVhy9P93)
- **向胸片迁移的设计假设。** 可以先读入预计算候选，让标注者依次确认、驳回、修边或自行补画，保留“未审核”和“不确定”两种状态。组会上用一例确认这条流程是否符合导师预期。讨论记录中的另一项能力是用胸片报告定位异常；可用 MS-CXR 及公开图文模型单独研究。页面提到的答案检查与导师要求的专家间一致性分别评估，后者需要多位标注者独立审核同一病例。
- **导师分享的小红书文章（待核对）**。保留原始资料线索；正文可读后，提取能复现的交互动作或追溯到作者论文的条目，再决定放进哪一节。 [文章入口](https://www.xiaohongshu.com/explore/6b03ee04000000002a01ee37)

## 周五汇报

**2026 年 12 月 4 日 · 一页两栏提纲**（截至 11 月 26 日）

| 本周已完成的调研 | 下周拟验证的内容 |
| --- | --- |
| 对照四篇推荐论文，提取了“报告关联区域、候选审核、视觉证据、少样本适配”四个可借鉴点。 | 请导师挑一个类别和三例典型问题，画一张“原候选 → 人工操作 → 最终掩码”的流程示意。 |
| 从 CVAT 与 MONAI Label 的文档梳理出点框编辑、片内漏标提示、跨病例反馈更新三种不同操作。 | 走查一次真实编辑过程，记录修正所需操作，以及错类别、错边界、漏候选分别应怎样保存。 |
| 整理三套公开胸片数据和五项评测，明确准确性与标注者间一致性需要不同的比较对象。 | 选一张有人工参考的胸片试做叠加，确认类别、坐标与实例；记录能否取得独立标注用于一致性实验。 |

**希望导师在会上帮助确定**

1. 首个病灶类别选哪一个？ChestX-Det 上哪两个类别适合首先比较漏检与边界错误？
2. 对反馈闭环，首轮验收看候选重排序的效果，还是希望最终做一次分割模型微调？是否先验证在公开数据的留出患者上的改善？
3. 仅据公开多读者标注能描述多大分歧？需要真实使用对照才能回答哪些问题？

按 2027 年 3–4 月完成倒排，建议 **12 月**跑通单病例编辑与多类别导出，**1 月**完成主动提示和一次反馈更新，**2 月**完成对照评测，**3 月**整理实验、论文和演示，**4 月**预留修改。具体节点在样例和标注者可用性明确后调整。
