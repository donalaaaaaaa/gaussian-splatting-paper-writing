# 3DGS / 4DGS 顶刊顶会插图设计、无框现代原理图与图注规范

本手册基于 2024–2026 年 **56+ 篇代表作**（含 ACM TOG、IEEE TPAMI、IJCV、IEEE TVCG、TIP/TMM/TCSVT、T-RO/IJRR 及 CVPR/ECCV 原版矢量 PDF 插图与 `.tex` 编译宏拆解）归纳，给出首页 Teaser、总分架构图群、**方法章内嵌“开 vs 关”微消融对比小图**、**无框开放画布 2D Flatland 原理图（附禁用老式 Matplotlib 方框柱状图审美红线）**、信号级误差图、LaTeX 原生像素裁切宏与自包含图注规范。

## 目录
1. 首页 Teaser（Fig. 1）的 6 种黄金范式与模板宏规范
2. 总览 Pipeline、IEEE “1+N 子模块框图”与**方法章内嵌“开 vs 关”微消融小图**
3. ACM TOG 招牌重器：1D / 2D Flatland 几何截面原理图与**现代无框开放画布审美（禁老式 Matplotlib 框图）**
4. 定性对比列序、信号级残差图与 LaTeX 零失真裁切黑科技
5. 自包含三段式/四段式图注（Caption）公式
6. 配色、字体与出图前 13 项红线工程自检清单

---

## 1. 首页 Teaser（Fig. 1）的 6 种黄金范式与模板宏规范

动笔画 Fig. 1 前，先写下**“审稿人花 8 秒只看 Fig. 1 必须记住的一句话结论”**，并匹配目标模板宏：
- **ACM TOG (`acmart`)**：100% 在 `\maketitle` 前使用 `\begin{teaserfigure}` 横跨首页双栏；
- **IEEE VR / ISMAR TVCG (`vgtc`)**：使用 `\teaser{\includegraphics[width=0.93\linewidth]{...}}`（宽度严禁超出摘要块宽度，见 [VRGaussianAvatar](https://arxiv.org/abs/2602.01674)）；
- **IEEE Transactions (`IEEEtran`) / CVPR**：双栏置顶 `figure*` 或右栏顶置紧凑功能闭环图 `figure`（[Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868)）。

### 六大高命中 Teaser 构图范式
1. **正面对决 + 半透明深色硬核数字条**（[FreeTimeGS](https://arxiv.org/abs/2506.05348)、[AnchorSplat](https://arxiv.org/abs/2604.07053)、[HAC++](https://arxiv.org/abs/2501.12255)）：`GT | Ours | 最强基线` 并列，角落印 `Ours: 450 FPS | Dyn PSNR 29.38 dB`，或同格配 3D 椭球俯视图 + RGB/Depth 特写。
2. **质量–速度–体积三维气泡帕累托图**（[4DGS-1K](https://arxiv.org/abs/2503.16422)、[CDGS](https://arxiv.org/abs/2602.03538)、[MEGA](https://arxiv.org/abs/2410.13613)）：横轴速度/体积、纵轴 PSNR、圆面积编码 `#GS` 或 `MB`，红色箭头直标 `41× smaller, 9× faster`。
3. **机制病灶示意 + 前后疗效拼盘**（[SteepGS](https://arxiv.org/abs/2505.05587)、[FAGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bd57866e2a07b38651611d185cbf50a1-Abstract-Conference.html)、[DropoutGS](https://arxiv.org/abs/2504.09491)）：左画鞍点/频谱冲突/训测损失分叉，右跟渲染与点云密度对比。
4. **输入到下游编辑/交互重仿真能力长廊**（[Hierarchical 3DGS](https://arxiv.org/abs/2406.12080) 数万相机轨迹 -> 分块建树 -> 实时漫游；[Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868) 单目河流视频 -> 提取流体资产 -> 置入障碍物重仿真；[LiHi-GS](https://arxiv.org/abs/2412.15447) `205m` 超远距变道编辑）。
5. **三维相机视锥难例叙事型**（[USplat4D](https://arxiv.org/abs/2510.12768)、[DriveSplat](https://arxiv.org/abs/2508.15376)）：左侧画出青色训练视锥轨迹与远离轨迹的**醒目红色极端测试视锥**（或黄色圈出基线冗余高斯团簇），右侧展示对手几何撕裂 vs 本文结构完整。
6. **统计流形病灶 / 通用管线卡位型（IEEE TIP / TCSVT 原生偏好）**：
   - [CoherentGS](https://arxiv.org/abs/2512.10369) (TCSVT'26) Fig. 1 直接并列 3 视角下基线与本文的 **t-SNE 特征簇散点图**（一眼看清视角碎片化 vs 流形凝聚）；
   - [SALVQ](https://arxiv.org/abs/2509.13482) (TIP'26) Fig. 1 画出锚点神经压缩共用流水线，用高光色块指出前人全在改 Context Model 而唯独忽略中间 Quantizer，3 秒钟确立生态位。

---

## 2. 总览 Pipeline、IEEE “1+N 子模块框图”与方法章内嵌“开 vs 关”微消融小图

### 2.1 总览架构图的 6 条硬规则
1. **左到右前向流 + 虚线回折监督流**：渲染输出在最右侧，训练期才存在的 GT 监督与损失框用虚线箭头回折连接（[PGSR](https://arxiv.org/abs/2406.06521) Fig. 4）；若训练态与推理态差异极大，直接拆成两张清爽独立图（[FPGS](https://arxiv.org/abs/2503.09635) IJCV'26）。
2. **3–4 个低饱和莫兰迪色块分区并挂章节号**：标题直标 `Stage 1 (Sec. 3.1)` 或四色 L 型咬合分区（[Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868) Fig. 2）。
3. **全节点嵌入真实中间渲染缩略图（严禁空白英文方框）**：凡经过深度图、平面距离图、法向图、不透明度图、光流场或三维点云包围盒的环节，一律嵌入同一示例场景的真实渲染小图！
4. **状态图标与前后端泳道隔离**：`❄️` 标冻结预训练模型，`🔥` 标可训练模块；混合系统用暖橙/冷蓝双泳道隔离 Unity/HMD 前端与 Python/CUDA 后端（[VRGaussianAvatar](https://arxiv.org/abs/2602.01674) Fig. 2）。
5. **跨图跨公式个体颜色贯穿**：粗/细分辨率网格（如 [CC-4DGS](https://arxiv.org/abs/2609.02184) 全程红=粗网格、蓝=细网格）、图模型节点与公式彩色下括号（[GraphiXS](https://arxiv.org/abs/2601.19843)）严格同色。
6. **框内直印核心短算式与输出通道数**：如在解码头旁标明 `out = 3, 3, 4, 1, 48`（[CC-4DGS](https://arxiv.org/abs/2609.02184) Fig. 2f），审稿人无需翻正文即可核对维度。

### 2.2 顶刊长文制胜布局：“1 张双栏总览 + 2–4 张单栏子模块微观框图”
会议论文常把所有细节挤爆一张 `Fig. 2`；而 IEEE TPAMI / TIP / TCSVT / TVCG 长文推崇**母子图群解耦**：
- **[PaMoSplat](https://arxiv.org/abs/2605.10307) (TCSVT'26) `1+4` 典范**：`Fig. 1 (figure*)` 画两阶段全局演进，紧跟 4 张单栏 `figure`——`Fig. 2` 部件图聚类框图、`Fig. 3` 差分进化光流配准几何图、`Fig. 4` 光流失效部件惯性纠偏示意、`Fig. 5` 双腿内部可学习刚度边权图。
- **[DriveSplat](https://arxiv.org/abs/2508.15376) (TCSVT'26) & [Gaussian-LIC2](https://arxiv.org/abs/2507.04004) (IJRR'26)**：总览之外单画静态近/中/远场软门控图、非刚体 `AnchorFlow` 多头传播框图、以及 CUDA $16\times 16$ Tile 剔除与 32-Gaussian Bucket 无原子冲突线程映射图。
- **[SALVQ](https://arxiv.org/abs/2509.13482) (TIP'26) Fig. 2**：单画 `(a)–(e)` 等面积正方形 Voronoi 胞腔（USQ）vs 菱形/六边形胞腔（LVQ），标出对角相关特征下最近邻码字间距优势。

### 2.3 方法章最时髦的伴随配图：内嵌“开 vs 关”微消融对比小图（In-Method Switch Micro-Figure）
在进行专册 `02 §4.1` 的**核心段五步推进闭环**时，2024–2026 年高分论文最有效的视觉杀招不是画抽象空框，而是**直接在方法小节旁边放一张单栏 `\begin{figure}[t]` 的“无此模块 vs 有此模块”实拍对比小图**，把第 1 拍（痛点伪影现场）与第 4–5 拍（破局修复效果）当场钉死：
- **[Street Gaussians](https://arxiv.org/html/2401.01339v3) (ECCV'24) `Fig. 3`（内嵌于 `§3.1 4D SH` 旁）**：上行展示输入序列随位置变化的光照反射，下行直接并列 `w/o 4D SH`（车身出现斑驳伪影）vs `w/ 4D SH`（车漆高光干净平滑），读者不用翻到实验章已彻底信服。
- **[Octree-GS](https://arxiv.org/html/2403.17898v2) (IEEE TPAMI'25) `Fig. 4`（内嵌于 `§IV-B2 Anchor Pruning` 旁）**：左列 `(a) w/o view-frequency` 满屏刺眼悬浮块并印上 `PSNR / Storage`，右列 `(b) w/ view-frequency` 悬浮物全消且体积骤降，图文咬合浑然天成。
- **[DeSiRe-GS](https://arxiv.org/html/2411.11921v2) (CVPR'25) `Fig. 3 & Fig. 4`（内嵌于 `§4.3` 旁）**：左画未加尺度约束时疯长的巨型椭球与跨视角深度拉花，右画压扁与跨视角一致性约束后贴合路面的平整圆盘。

---

## 3. ACM TOG 招牌重器：1D / 2D Flatland 几何截面原理图与现代无框开放画布审美

当方法涉及射线求交、深度无偏性、时空平面分解、层级合并或多跳折射时，画三维透视图往往乱作一团。学习 ACM TOG 将三维空间压成 **二维俯视截面（2D Flatland）配一维射线波形（1D Ray Profile）**：

### 3.1 四大经典 Flatland 截面构图模板
1. **俯视扇形视锥 + 右下角 1D 射线脉冲内嵌图（[StopThePop](https://arxiv.org/abs/2402.00525) `Fig. 2 & Fig. 3`）**
   - 底部画针孔相机发出实线主光轴 $\mathbf{v}$ 与虚线查询视线 $\mathbf{r}$，穿过蓝/绿两个二维渐变高斯核；
   - 将原版按视图 $z$ 排序画成以相机为圆心的**同心圆弧（球壳投影）**，一眼看出蓝弧比绿弧近；随即在右下角嵌入**沿视线 $\mathbf{r}$ 展开的 1D 高斯波形与峰值竖条**，揭示沿 $\mathbf{r}$ 实为绿峰在前、蓝峰在后，瞬间讲透旋转跳变根源！
2. **相机空间 `(a) 曲弧` vs 射线空间 `(b) 直线` 左右同构拉直图（[RaDe-GS](https://arxiv.org/abs/2406.01467) `Fig. 3`）**
   - 左图 `(a)` 在笛卡尔相机空间画发散光线穿过倾斜高斯，峰值交点连成**弯曲绿弧**；右图 `(b)` 在 EWA 局部仿射射线空间把所有光线画成**水平平行线**，弯曲绿弧瞬间被仿射切变拉直为一条**笔直绿线段**，无需代数推导即令读者顿悟共面光栅化定理。
3. **2D 屏幕扫描线切面 + 垂直对齐三层 1D 衰减曲线（[Hierarchical 3DGS](https://arxiv.org/abs/2406.12080) `Fig. 2`）**
   - 左侧展示两个子高斯投影切过一条水平扫描线；右侧严格对齐横坐标叠放三层 1D 曲线：独立钟形曲线 -> $\alpha$-blending 平顶慢衰减合成曲线 -> 紫色父高斯**以虚线拱顶冲破水平线 `1` 再截断**，一眼讲透为何内节点必须引入 `falloff > 1`。
4. **2D 闭合流形 + 三步迭代收敛分镜图（[TransparentGS](https://arxiv.org/abs/2504.18768) `Fig. 5`）**
   - 用深蓝闭合曲线代表三维场景流形，内部放橙色探针点（被遮挡探针半透明淡化），用 `(a) 1st -> (b) 2nd -> (c) 3rd iter` 分镜配合绿切线与灰虚线（与伪代码注释颜色严格同名！）展示视差逐步归零。

### 3.2 【审美红线】彻底摒弃老式 Matplotlib 方框柱状图，执行 2025–2026 无框开放画布矢量规范

在生成方法原理图、时空分解示意图或 2D Flatland 几何图时，**严禁直接输出带浓重 2016 年理工实验报告陈旧感的默认 `matplotlib` 框图**！对照执行以下四禁四立：

| 维度 | ❌ 严禁出现的过时老气画法（2016 式 Matplotlib 味） | ✅ 2025–2026 顶会顶刊现代矢量审美（Illustrator / Figma / TikZ / 精调无框 SVG） |
| :--- | :--- | :--- |
| **画布与外框** | 四面封死黑实线坐标框（4-sided box）+ 灰底色块（`#F8FAFC`）+ 纵横交错的刻度虚线网格，把概念图关进坐标纸笼子里 | **纯白无外框开放画布（Frameless Open Canvas）**：彻底隐去上/右边框（`spines['top'/'right'].set_visible(False)` 或纯白底 SVG/TikZ），仅在确需指明轴向时画极简开放 L 型细箭头轴 |
| **高斯基元质感** | 实心填充 + 粗黑/粗红硬描边椭圆（`patches.Ellipse(..., lw=1.0)`），毫无半透明核衰减特征，像十年前 PPT 流程图 | **径向半透明柔光衰减（Radial Alpha-Falloff Splat）**：中心不透明度 60%–80% 向外平滑衰减至 0%，无硬边实线框，直观传达可微高斯核本质 |
| **配图组合逻辑** | 在几何原理图右半边**强行拼一张红蓝灰三色常规柱状图去复读主表里已有的 PSNR 数字**（既浪费版面又拉低整页档次） | 右侧只配**真正有信息增量的视觉闭环**：要么配流向解耦胶囊图/1D 射线响应波形，要么直接嵌入真实渲染图像的局部放大对比（`Ghosting vs Clean`） |
| **配色与标注框** | 高饱和刺眼正红（`#DC2626`）配正蓝（`#2563EB`）+ 默认圆角方框 `annotate` 箭头横穿曲线或压住图例 | **低饱和克制色盘**（冷石板灰 `#64748B` 表静态/背景，单点高光钴蓝 `#2575FC` 或青绿 `#0D9488` 表核心动态机制）+ 无边框留白标注或正交避让引导线，任何文字与曲线保持 $\ge 6\text{ pt}$ 呼吸间距 |

> **工程落地提示**：若在沙盒无 GUI 环境中必须用脚本出矢量 `.pdf` 原理图，优先直接用 **原生 SVG / TikZ 转 PDF（`cairosvg` / `rsvg-convert` / `lualatex`）** 绘制带 `<radialGradient>` 半透明高斯核的无框开放画布矢量图；仅对多点实测折线（如 RD 曲线、收敛曲线）使用去上右边框（despined）的精调科学曲线图。

---

## 4. 定性对比列序、信号级残差图与 LaTeX 零失真裁切黑科技

1. **铁律列序**：`Ours`（及 `Ours-Compressed`）必须紧贴 `GT`（如 `GT | Ours(CDF) | Ours(CDF+CCA) | Baselines`，见 [CC-4DGS](https://arxiv.org/abs/2609.02184) Fig. 4），最小化眼球比对距离。
2. **局部放大框语义分工与局部 PSNR 叠印**：
   - 多色框固定绑定物理部位：如天蓝框专框人脸五官、橙框专框衣物褶皱（[VRGaussianAvatar](https://arxiv.org/abs/2602.01674)）；红箭头标 LiDAR 盲区、绿框标漂浮物、黄框标高频几何细节（[Gaussian-LIC2](https://arxiv.org/abs/2507.04004) Fig. 15）；
   - 右上角可直接叠印框内 `Per-region PSNR`（[GraphiXS](https://arxiv.org/abs/2601.19843)）。
3. **超越 RGB 的四类信号与几何伴随图**：
   - **Y 通道亮度残差热力图**（[SALVQ](https://arxiv.org/abs/2509.13482) Fig. 5）或 `plasma / inferno` L1 误差图（[SteepGS](https://arxiv.org/abs/2505.05587)）；
   - **2D FFT 傅里叶频谱对比图**（[CoherentGS](https://arxiv.org/abs/2512.10369) Fig. 9，揪出扩散基线的方向性条纹伪影）；
   - **三维锚点字节体积热力图 + 码流占比饼图**（[CRP-GS](https://arxiv.org/abs/2609.23005) Fig. 6b & Fig. 7）；
   - **等尺寸高斯球心空间投影图**（[DenseSplat](https://arxiv.org/abs/2502.09111) Fig. 6，把所有球心画成等大蓝点铺在地板上，一眼看穿像素反投影近密远疏与遮挡空洞）。
4. **三大 LaTeX 原生零失真裁切与矢量叠字宏（取自顶刊 `.tex` 源码）**：
   - **编译期像素级同步视口裁切**（[StopThePop](https://arxiv.org/abs/2402.00525) `results.tex`，免外部脚本重复存图失真）：
     ```latex
     \pdfpxdimen=\dimexpr 1 in/72\relax
     \includegraphics[clip, width=\linewidth, viewport=1000px 467px 1088px 516px]{figs/render_ours.png}
     ```
   - **TikZ 原生 4 倍红圈放大镜宏**（[Hierarchical 3DGS](https://arxiv.org/abs/2406.12080) `evaluation.tex`）：
     ```latex
     \usetikzlibrary{spy}
     \newcommand{\spyimg}[4]{% #1:width #2:file #3:focus_coord #4:lens_coord
       \begin{tikzpicture}[spy using outlines={circle,red,magnification=4,size=1.4cm,connect spies}]
         \node[inner sep=0] {\includegraphics[width=#1]{#2}};
         \spy on #3 in node at #4;
       \end{tikzpicture}}
     ```
   - **`overpic` 矢量数学标签与文献引用叠印**（[PolGS++](https://arxiv.org/abs/2603.10801)、[TransparentGS](https://arxiv.org/abs/2504.18768)）：底图导出纯无字高清图，在 `.tex` 中用 `\begin{overpic}[width=\linewidth]{fig.pdf} \put(12,85){\footnotesize Ours} \end{overpic}` 叠字，确保缩放多少倍文字都与正文 LaTeX 字体 100% 锐利统一且支持 `\cite{}` 可点击跳转！

---

## 5. 自包含三段式/四段式图注（Caption）公式

顶刊长图注普遍包含 3–6 句（可用 `\captionsetup{font={footnotesize}}` 省版面，见 [PGSR](https://arxiv.org/abs/2406.06521)）：
1. **粗体总括短语**：`\textbf{Effect of dense hash encoding on dynamic reconstruction quality.}`
2. **实验控制条件与带数字结论**：交代对比时间戳（如 `$t=10, 97, 270$`）、控制变量声明（如“未开启点云压缩以单独隔离形变场影响”，见 [CC-4DGS](https://arxiv.org/abs/2609.02184) Fig. 7；或“故意使用原版预训练模型权重以暴露其排序伪影”，见 [StopThePop](https://arxiv.org/abs/2402.00525) Fig. 4）及核心指标提升。
3. **视觉词典 + 焦点部位归因**：点明色棒范围（如 `500m` 白色天空阈值）、框线/箭头颜色分工，直指具体部位（车轮拖影、手臂双影、薄辐条）的物理成因，末句附 `Best viewed zoomed in.`。

---

## 6. 配色、字体与出图前 13 项红线工程自检清单

- [ ] **【审美防过时核查】零老式 Matplotlib 四面方框与复读柱状图**：确认所有方法原理图与几何截面图均采用纯白无外框开放画布、径向渐变半透明高斯核与低饱和克制色盘，且绝未在方法原理图旁拼贴复读主表数字的常规三色柱状图。
- [ ] **【头号避坑】严查导出 PDF 画板外草稿残留！**（真实案例警示：[VRGaussianAvatar](https://arxiv.org/abs/2602.01674) 的 `2_system_3.pdf` 因未裁切画板底部留白，竟在原图中残留了未删的实验室 Logo、孤立公式草稿与半截人物抠图！）出图后必须用 `pdfcrop` 紧缩边界，并用 `pdftoppm -png -r 200` 整页渲染放大 400% 全幅扫描！
- [ ] **零中文草稿图层与拼写错误**：删除 Illustrator / Figma / PPT 中隐藏或蒙版外的中文备注图层。
- [ ] **Type 42 字体嵌入**：实测数据曲线图必设 `rcParams['pdf.fonttype'] = 42` 与 `ps.fonttype = 42`，杜绝 Type 3 字体被 IEEE PDF eXpress 拒收。
- [ ] **最小字号底线**：缩放到单栏 `8.5 cm` / 通栏 `17.5 cm` 后，所有坐标轴刻度与角标字号 $\ge 7\text{ pt}$。
- [ ] **定性裁剪零像素偏移**：所有方法放大框严格同像素坐标裁切，`Ours` 紧贴 `GT`。
- [ ] **色标范围与无障碍线型锁死**：同行深度图/误差图锁定相同 `[vmin, vmax]`（用 `plasma / turbo / viridis / magma`，禁用 `jet`）；折线图同时用颜色 + 不同几何 marker（`● ■ ▲ ◆ ★`）编码，兼容黑白打印。
- [ ] **三维视角完全同步**：点云/网格/椭球俯视图在 `viser / SIBR / Blender` 中用脚本锁死同一相机外参与 FOV。
- [ ] **跨图方法配色一致**：`Ours` 在散点图、RD 曲线、收敛曲线中保持同一主色，不与“红色=高误差/不确定性”在同一图内冲突。
- [ ] **子图 `(a)(b)(c)` 标签与图注一一闭合**，无遗漏说明。
- [ ] **正文交叉引用完整无误**，无悬空未引用图或错误图号。
- [ ] **无位姿/外推平移主动免责**：若测试期位姿对齐带来 1–2 像素全局微移，在图注主动点明源于对齐协议而非几何退化（[AnySplat](https://arxiv.org/abs/2505.23716)）。
- [ ] **PDF 体积控制**：位图图层控制在 300–600 DPI，确保总包低于投稿系统 20–50 MB 上限。
