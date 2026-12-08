# 同一张气胸胸片怎样从预标注变成定稿？

2026-12-08，在 **CVAT Community 2.84.0** 和 **Label Studio Community 1.23.2** 中打开同一张 1024 × 1024 的公开胸片，导入同一份带错的多边形初稿。下面六组图来自两个编辑器的实际操作，每组左图为 CVAT，右图为 Label Studio。点图可查看原尺寸。

读图时请留意三处位置，左右均按屏幕方向。**A 在右上**，初稿的一个顶点向左多伸出 35 像素。**B 在右下**，是参考掩码中的一条细长区域，初稿将它整处漏掉。**C 在左上**，是额外加入的六边形误报。三个错误均为走查时人为设置。[SIIM–ACR 原竞赛](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation) · [胸片及其配对掩码的 PNG 来源](https://www.kaggle.com/datasets/vbookshelf/pneumothorax-chest-xray-images-and-masks)

## 1. 打开共同初稿

| CVAT | Label Studio |
| --- | --- |
| 打开 **Job 1**。预标注已作为作业的对象载入，右侧 Objects 显示对象 1（A）与 2（C）。 | 进入 **Label Stream**。项目使用名为 `shared-v1` 的预测创建可编辑标注，右侧 Regions 显示两个同类区域。 |
| ![CVAT 初稿，右上 A 与左上 C 对应两个有编号的对象](images/cvat-label-studio/cv-01.png) | ![Label Studio 初稿，画布显示 A、C，Regions 列出两项](images/cvat-label-studio/ls-01.png) |

## 2. 删除左上误报 C

| CVAT | Label Studio |
| --- | --- |
| 指针移入六边形以激活对象 2，按 **Delete**。侧栏只剩对象 1。 | 先点击六边形选中区域，再按 **Backspace**。Regions 只剩一项。 |
| ![CVAT 删除对象 2 后，左上六边形消失](images/cvat-label-studio/cv-02.png) | ![Label Studio 删除误报后仅保留右上区域](images/cvat-label-studio/ls-02.png) |

## 3. 补画右下漏标 B

| CVAT | Label Studio |
| --- | --- |
| 在左侧点多边形工具，选 **Shape**，沿 B 依次点 13 个顶点，按 **N** 结束。新对象编号为 3。 | 按 **1** 选中本项目的 Pneumothorax 多边形标签，沿同一组顶点绘制，最后再点一次首点闭合。新区域出现在 Regions 中。 |
| ![CVAT 补画右下细长多边形后，对象列表显示 1 和 3](images/cvat-label-studio/cv-03.png) | ![Label Studio 补画右下区域后，Regions 恢复为两项](images/cvat-label-studio/ls-03.png) |

## 4. 拖回右上 A 的越界顶点

| CVAT | Label Studio |
| --- | --- |
| 悬停 A 显示控制点，将左侧突出的顶点从原图坐标 `(615, 233)` 向右拖回 `(650, 233)` 附近。 | 按 **Esc** 退出绘制，点击 A 选中轮廓，拖回同一顶点，再按 **Esc** 取消选择。 |
| ![CVAT 修边后，上方轮廓显示可拖动的控制点](images/cvat-label-studio/cv-04.png) | ![Label Studio 取消选择后，上方轮廓左缘已收回](images/cvat-label-studio/ls-04.png) |

## 5. 提交前逐处复核

此时两端都显示两个区域，与初稿数量相同。逐处检查才能确认左上 C 已删除、右下 B 已补回，同时还要看右上 A 的边缘是否收回。

| CVAT | Label Studio |
| --- | --- |
| 依次将指针移到 A、B，对照画布与 Objects 中的对象 1、3，检查 **Items: 2**。 | 依次点选 A、B，在画布和 Regions 之间核对位置、类别，确认 **Submit** 可用。 |
| ![CVAT 提交前核对两个保留对象](images/cvat-label-studio/cv-05.png) | ![Label Studio 提交前选中区域核对，Submit 按钮可用](images/cvat-label-studio/ls-05.png) |

## 6. 提交并确认定稿

| CVAT | Label Studio |
| --- | --- |
| 本次先点 **Save** 保存对象修改，再选 **Menu → Finish the job → Continue**。在 Jobs 列表中可核对作业阶段为 `annotation`、状态为 `completed`。 | 点 **Submit** 后，Task 2 中创建了 Annotation 1。重新打开任务，顶部可分别选中操作者的定稿和 `shared-v1` 原预测。 |
| ![CVAT Jobs 列表中 Job 1 已标记 completed](images/cvat-label-studio/cv-06.png) | ![Label Studio 重新打开任务，顶部并列显示人工定稿与 shared-v1 预测](images/cvat-label-studio/ls-06.png) |

## 用时与定稿核验

| 本次走查 | CVAT | Label Studio |
| --- | ---: | ---: |
| 打开至初稿出现 | 11.47 秒 | 2.96 秒 |
| 删除误报 C | 0.10 秒 | 0.07 秒 |
| 补画漏标 B | 0.62 秒 | 0.20 秒 |
| 拖回 A 的顶点 | 0.39 秒 | 0.18 秒 |
| 提交前自查 | 0.04 秒 | 0.05 秒 |
| 保存并提交 | 2.03 秒 | 0.23 秒 |
| **各步用时之和** | **14.66 秒** | **3.69 秒** |
| **定稿对公开掩码的 Dice**（共同初稿为 0.7543） | **0.9774** | **0.9761** |

两端都从服务端读回了 A、B 的定稿。将多边形顶点取最近整数，在原图网格填充并取并集，再与公开像素掩码计算 Dice。CVAT 保留了原对象 1，并为 B 分配新编号 3。Label Studio 保存了新的标注记录，原预测仍可打开，便于回看哪一处是后来补画的。

计时来自 Playwright 驱动 Chrome 的单次成功操作，操作者事先知道错误位置和补画坐标，复核由同一操作者完成。合计使用各步原始时长，截图、导入和事后核验另计。本次时间差主要发生在打开作业时。医生发现漏标和判断边界的耗时需另行测量。
