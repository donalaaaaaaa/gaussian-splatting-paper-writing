# 正文章节架构、微观五步叙事引擎与 11 类“机理证明（Why It Works）”手册

在 2024–2026 年 3DGS/4DGS 顶刊顶会审稿中，方法章最常见的两极翻车是：（1）写成只有网络框图和损失函数加权和的流水账（被批为 `engineering stitching`）；（2）走向另一个极端——写成冷冰冰的“工程说明书/审稿审计单”（先罗列一大串枯燥定义、突兀甩出公式，最后才单开一段生硬的“机理剖析”补丁块，毫无阅读推力）。

本手册基于 56+ 篇代表作（含 38 篇顶刊 `.tex` 源码及 Street Gaussians、DeSiRe-GS、Octree-GS、PVG、RaDe-GS 等跨流派源码逐段比对）总结**顶刊宏观章节树、符号与字节记账规范、Preliminaries 裁剪术、微观段落“五步推进闭环（含两层痛点与两类克制边界）”及 11 种硬核机理证明范式**。

## 目录
1. 顶刊正文章节架构（12–22 页不注水的 4 种经典布局）
2. 符号纪律、数值边界交底与字节级参数记账规范
3. Preliminaries 的五种高段位写法
4. 方法段落微观叙事引擎：核心创新段“五步闭环”、两层痛点封堵与两类克制边界
5. 十一种“为什么有效”的硬核机理证明范式

---

## 1. 顶刊正文章节架构（12–22 页不注水的 4 种经典布局）

顶刊篇幅是会议的 1.5–2.5 倍，切忌靠堆砌套话拉长正文，而应采用以下 4 种经源码验证的立体骨架：

1. **IEEE Transactions 标准罗马数字六章制（代表：[CRP-GS](https://arxiv.org/abs/2609.23005) TIP'26、[SALVQ](https://arxiv.org/abs/2509.13482) TIP'26、[CoherentGS](https://arxiv.org/abs/2512.10369) TCSVT'26）**
   - `Sec. I Introduction` -> `Sec. II Related Work` -> **`Sec. III Preliminaries`（独立一级章，专讲靶子公式或跨学科数学母体）** -> `Sec. IV Methodology`（Overview + 首尾咬合子模块 + 归一化联合目标） -> `Sec. V Experiments`（主表 + BD-rate/跟踪双表 + 独立字节/耗时核算节 + 替代设计消融） -> `Sec. VI Conclusion`。
2. **ACM TOG 前置“病灶解剖室”与多一级章平铺制（代表：[StopThePop](https://arxiv.org/abs/2402.00525) TOG'24、[Hierarchical 3DGS](https://arxiv.org/abs/2406.12080) TOG'24、[DualGS](https://arxiv.org/abs/2409.08353) TOG'24）**
   - **前置证伪小节**：在正式方法登场前连设 `§3.1–3.3`（配定量小表与伪影图），依次证伪“原版全局排序作弊”、“逐像素全排序慢 150 倍”与“瓦片中心排序接缝断裂”，把读者逼到唯一正确的设计路线上。
   - **按系统生命周期拆多一级大章**：不把所有内容塞进臃肿的 `§3 Method`，而是平铺为 `§4 表示与层次结构` -> `§5 压缩与内节点优化` -> `§6 大场景分块训练` -> `§7 C++/Unity 实时播放器或真机采集系统`。
3. **IEEE TPAMI 分析专章 + 空间分布讨论 + 真机系统制（代表：[Mini-Splatting2](https://arxiv.org/abs/2411.12788) TPAMI'26、[GPS-Gaussian+](https://arxiv.org/abs/2411.11363) TPAMI'25）**
   - `Mini-Splatting2` 采用 8 章架构：在方法前单立 **`§3 Geometric Analysis`**（放先导失败实验），双方法分立 `§4 Structure-Aware` 与 `§5 Region-Prioritized`，实验后单立 **`§7 Spatial Distribution Discussion`**（用自定义 KNN 归一化密度曲线做理论复盘并诚实展示无纹理反例）；`GPS-Gaussian+` 单立 **`§6 Live-Demo Systems`** 展示多相机实时捕捉管线。
4. **“立新模块 -> 紧跟开销化解专节”成对咬合制（代表：[CC-4DGS](https://arxiv.org/abs/2609.02184) TVCG'26）**
   - 当 `Sec. IV-B` 提出在线神经哈希解码省下 97% 存储时，不等到审稿人质疑算力，紧接单开 **`Sec. IV-C Overcoming the Computational Overhead`**，用体素共享顶点复用（Vertex Reuse）与时空特征缓存将稳态帧耗时压至 `0.8 ms`。

---

## 2. 符号纪律、数值边界交底与字节级参数记账规范

1. **独立符号速查表与多空间严格隔离**：
   - 涉及多探针或多传感器坐标系时，在方法开篇内嵌紧凑 `Notation Table`（如 [TransparentGS](https://arxiv.org/abs/2504.18768) `Tab. 2`；[Gaussian-LIC2](https://arxiv.org/abs/2507.04004) `Tab. 5` 用机器人学 Craig 角标 `${}^W_C\mathbf{T}(t) \in \mathit{SE}(3)$` 统一世界/IMU/雷达/相机四系）。
   - 跨投影空间变换用撇号严格隔离：如 [RaDe-GS](https://arxiv.org/abs/2406.01467) 用无撇号 $(\mathbf{x}, \mathbf{\Sigma}, \mathbf{v})$ 表笛卡尔相机空间，加撇号 $(\mathbf{u}, \mathbf{\Sigma}', \mathbf{v}')$ 表非笛卡尔 EWA 射线空间。
   - 动态 4DGS 显式切分“带时间下标 $t$ 的时变参数 $(\boldsymbol{\mu}_t, \mathbf{q}_t, \mathbf{c}_t)$”与“无时间下标的跨帧冻结静态参数 $(\mathbf{s}, o, pi)$”（[PaMoSplat](https://arxiv.org/abs/2605.10307)），且渲染器算子 $\mathcal{S}(\cdot)$ 绝不与旋转矩阵 $\mathbf{R}_i$ 符号撞车。
2. **退化奇异态的数值截断交底（图形学审稿加分项）**：
   - 高斯压扁成薄片或边界半透明时主动交代数值保护：如 [StopThePop](https://arxiv.org/abs/2402.00525) 写明将逆尺度矩阵 $S^{-1}$ 元素截断至 $10^3$ 消除薄核深度求逆奇异；[PGSR](https://arxiv.org/abs/2406.06521) 与 [MoDE](https://arxiv.org/abs/2607.08250) 明确交代哪些遮挡权重或共享规范空间分支执行了 `detach / stop_gradient`。
3. **超参数 `F / I / S` 三分类透明表**：
   - 学习 [Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868) `Table II`，将全管线超参标定为 **`F` (Fixed constant，跨全场景固定常数)**、**`I` (Initial value，可学习参数初值)** 与 **`S` (Scene-dependent，由输入场景几何直接决定的自适应量)**，彻底封死“逐场景手调”质疑（注：此表建议放在实现细节或优化小节旁作干净备查，不要横亘在核心方法段开头打断叙事推力）。
4. **字节级参数量与副信息（Side Information）硬核记账**：
   - 严禁只写模糊的 `"negligible overhead"`！学习 [SALVQ](https://arxiv.org/abs/2509.13482) 当场列算式：`50` 维 SVD 格点基 $\mathbf{B}=\mathbf{U}\mathbf{\Sigma}\mathbf{V}^T$ 仅增 $50^2+50^2+50 = 5,050$ 个 float32 参数（**`0.02 MB`**）；学习 [CRP-GS](https://arxiv.org/abs/2609.23005) `Table V` 单列树连接索引与掩码写入码流的副信息成本（**`0.19 MB / 3.74%`**），并在率失真总损失分母精确写出待编码标量总数 $N(D_i+6+3K)$。

---

## 3. Preliminaries 的五种高段位写法

1. **极简两公式契约 + 末尾 3 行 `Limitation` 直立全章总靶子**（[PVG](https://arxiv.org/abs/2311.18561) IJCV'26、`FreeTimeGS`、`Video4DGen`）：压缩标准 3DGS 公式，在 `§3.1` 末尾紧跟 `\noindent{\bf Limitation}` 三句话点破静态参数化无法承载时变街景，顺滑桥接至 `§3.2` 本文表示。
2. **不抄 3DGS，专门形式化“对手范式的结构病根”**（[AnchorSplat](https://arxiv.org/abs/2604.07053) 写 $N = H \times W \times V$ 线性膨胀式；[PGSR](https://arxiv.org/abs/2406.06521) 直指标准深度渲染因 $\sum T_i\alpha_i < 1$ 产生的近端低估偏差）。
3. **砍掉独立 Preliminaries，改为“重审现有系统定量审计”**（[VCGS-SLAM](https://arxiv.org/abs/2403.11247) IJCV'26 在 `§2.1` 写完协方差立刻接闭式 KL 散度推导与 4 系统冗余实测表）。
4. **只写跨领域引入的“新数学/物理母体”**（[SALVQ](https://arxiv.org/abs/2509.13482) 整章写 `LVQ Preliminary` 对比 $O(nL)$ 与 $O(n)$ 搜索及格点空间填充效率；[PolGS++](https://arxiv.org/abs/2603.10801) 串联 Stokes-Mueller 偏振 pBRDF 与切空间齐次方程组；[MH-3DGS](https://arxiv.org/abs/2506.12945) 写细致平稳条件）。
5. **为未归一化核打严密数学补丁**（[4DGS Journal](https://arxiv.org/abs/2412.20720) 用 9 行分块矩阵舒尔补严格证明未归一化 4D 高斯核的条件边缘分解合法性）。

---

## 4. 方法段落微观叙事引擎：核心创新段“五步闭环”、两层痛点封堵与两类克制边界

跨 ECCV、CVPR、ICLR 与 IEEE TPAMI、IJCV、ACM TOG 的源码横向检验表明：**高可读性的方法章绝不是先把所有定义和公式干巴巴摆完、最后再贴一块“机理剖析”补丁**，而是让每个**核心创新子模块**内部自带流畅的因果呼吸感，同时在基础模块与纯数学推导上保持高度克制。

### 4.1 核心创新小节/段落的“五步推进闭环”（5-Beat Propulsive Module Loop）

在撰写你论文的 **2–4 个核心创新模块**（如新型动态编码器、几何耦合法向、视角频率剪枝、速度场蒸馏）时，按以下五拍在 1–2 个自然段内一气呵成：

1. **第 1 拍：现有的问题（Existing Bottleneck —— 优先采用“两层痛点封堵法”）**
   - **第一层（原生/前人方法失效现场）**：先把读者拉进具体的视觉伪影或几何退化现场（如：静态球谐无法表达运动车辆随全局位置改变的光照反光；或前人外挂独立法向向量忽略了与椭球尺度的几何耦合；或仅靠不透明度剪枝会在新视角留下欠优化的悬浮伪影）。
   - **第二层（顺手封死直觉笨办法，Two-Layer Trap Door）**：审稿人读完第一层痛点脑中往往立刻冒出一个简单替代方案——**当场用一句话把它堵死！**
     - 源码典范（[Street Gaussians](https://arxiv.org/html/2401.01339v3) `§3.1 4D SH`）：`"Simply representing object appearance with SH coefficients is insufficient... One straightforward solution is to use separate SH to represent the object for each timestep. However, this representation will significantly increase the storage cost."`
     - 源码典范（[DeSiRe-GS](https://arxiv.org/html/2411.11921v2) `§4.1`）：算出冻结特征余弦差异 $D$ 后，立刻堵死硬阈值法——`"Rather than applying a simple threshold to D to generate a motion mask, we propose an MLP decoder..."`
2. **第 2 拍：我们做了什么（What We Do —— 紧贴双重约束亮出最小结构动作与公式）**
   - 用 `Instead, we introduce...` / `To address this issue, we derive...` 紧咬第 1 拍引出你的具体设计，并顺势给出干净的核心公式（让公式成为你动作的自然数学缩写，而非从天而降的定义）。
3. **第 3 拍：内在作用机理（How / Why It Works —— 紧随公式当场点破信号或梯度路径）**
   - **绝不等到几段之后再回头解释**！就在公式下方用 1–2 句话讲清内部信号怎么流转、梯度怎么回传：
   - 源码典范（[DeSiRe-GS](https://arxiv.org/html/2411.11921v2) `§4.3.1 Normal Derivation`）：写出 $n = R\cdot\arg\min(s_1,s_2,s_3)$ 后当场点破梯度机理——`"With such formulation of the normal, the gradient can be back-propagated to the scale vector, rather than the appended normal vector, thereby facilitating better optimization of the Gaussian parameters."`
   - 源码典范（[Octree-GS](https://arxiv.org/html/2403.17898v2) `§IV-B2 Anchor Pruning`）：定义视角选中频率后立刻点破——`"which directly correlates with the received gradient."`
4. **第 4 拍：解决了什么具体问题（Problem Solved —— 精准扣回第 1 拍的病根）**
   - 明确呼应开头立下的靶子（如：`Minimizing L_v penalizes regions where velocity should be zero, effectively eliminating noisy outliers on static roads and buildings` — [DeSiRe-GS](https://arxiv.org/html/2411.11921v2) `§4.2`）。
5. **第 5 拍：有什么优势效果（Concrete Payoff —— 落到实效并锚定方法内嵌对比小图）**
   - 用一句实打实的收益收尾（省存储、提帧率、去悬浮物或跨视角几何一致），并**直接引用就插在该段落旁边的“开 vs 关”内嵌微消融对比图**（如 `"With the proposed model, we encode time information into appearance without high storage cost, as shown in Fig. 3"` — [Street Gaussians](https://arxiv.org/html/2401.01339v3)；`"effectively eliminates floaters, improving visual quality and significantly reducing storage, as demonstrated in Fig. 4"` — [Octree-GS](https://arxiv.org/html/2403.17898v2)）。

### 4.2 两大黄金克制边界（防止机械套模板沦为“车轱辘话推销”）

切忌把方法章里全部十几个段落都硬套五步法！源码实测揭示了顶会顶刊严格遵守的**两处留白克制**：

| 段落类型 | 代表源码实例 | 正确行文策略（克制什么） | 反面踩坑警示 |
| :--- | :--- | :--- | :--- |
| **类型 A：基础设定、坐标系与公共背景模块** | [Street Gaussians](https://arxiv.org/html/2401.01339v3) `§3.1 Background model`；[Octree-GS](https://arxiv.org/html/2403.17898v2) `§IV-A1 Anchor Definition`；[DriveSplat](https://arxiv.org/abs/2508.15376) `§3.1 Initialization` | **砍掉第 1 拍与第 5 拍**，采用零戏剧化的平实直叙（`"The background model is represented as a set of points in the world coordinate system..."`），快速交代清楚输入输出即收笔。 | 给常规体素化或世界系定义硬编一个夸张痛点、段末又喊一遍“极大提升了性能”，会让审稿人极度审美疲劳。 |
| **类型 B：纯图形学闭式几何/光学数学推导** | [RaDe-GS](https://arxiv.org/abs/2406.01467) `§3.2 Rasterizing Depth`（ACM TOG）；[StopThePop](https://arxiv.org/abs/2402.00525) `§4` | **2 句话极简立靶 + 先亮最终闭式解公式 + 纯净分步几何推导（砍掉段末第 5 拍吹捧语）**。例如 `RaDe-GS` 用两句话指出常数中心深度抓不住曲面细节后，直接摆出线性深度公式 $d = z_c + \mathbf{p}(\Delta u, \Delta v)^\top$，随后安静推导相机空间到射线空间的坐标变换，不夹杂任何推销形容词。 | 在严谨的定理或坐标变换推导末尾反复插入 `"achieving superior SOTA quality"` 会破坏数学纯粹性，显得底气不足。 |

### 4.3 复杂算子的“朴素版 -> 缺陷暴露 -> 修正版”阶梯链与工程边界辩护
- **三阶递进修正链**：当最终算子数学形式较复杂时，先写直觉朴素版并指出退化边界，再导出最终版：
  - [SALVQ](https://arxiv.org/abs/2509.13482) `§IV-B`：直接优化格点基 $\mathbf{B}$ 易奇异不可逆 -> 模板分解 $\mathbf{V\Sigma V^T G}$ 当 $\mathbf{\Sigma}\to\mathbf{I}$ 时退化为恒等映射无增益 -> 导出双正交 SVD 参数化 $\mathbf{B}=\mathbf{U\Sigma V^T}$（即便 $\mathbf{\Sigma}\to\mathbf{I}$ 仍保底为旋转超立方体对齐主成分方向！）。
  - [USplat4D](https://arxiv.org/abs/2510.12768) `§4.1`：局部极小二阶导标量方差 -> 未收敛区指示函数修正 -> 深度感知三维各向异性不确定性矩阵。
  - [3DGS²](https://arxiv.org/abs/2501.13975) `§4.2–4.3`：全属性 Hessian 存在投影零空间秩亏 -> 切平面子空间降维 + 对数障碍 -> $K=3$ 近邻视角预条件防单视角过冲。
- **主动为“不做更深/更广设计”做工程边界辩护**：
  - [CRP-GS](https://arxiv.org/abs/2609.23005) 主动解释为何只建**单跳（one-hop）根叶树**：多层深树会导致量化/掩码误差跨跳向下游累积传播且锁死串行解码顺序；[SALVQ](https://arxiv.org/abs/2509.13482) 主动解释为何不对偏移量用格点量化（因掩码导致各锚点有效维数可变，违反固定维格点空间要求）。
- **专设“与头号近邻竞品的数学对比小节”**（[MH-3DGS](https://arxiv.org/abs/2506.12945) `§4.4` 对比 `3DGS-MCMC`；[PolGS++](https://arxiv.org/abs/2603.10801) `§4.1` 对比隐式 SDF 梯度天然耦合 vs 显式 3DGS 法向/不透明度独立解耦导致的多解几何歧义）。

---

## 5. 十一种“为什么有效”的硬核机理证明范式

任何冲刺顶刊或顶会高分的论文，至少应从以下 **11 种机理武器**中选配 **2–3 种**自然融入方法章（配合五步闭环）或实验分析章：

### 范式 1：非凸优化/变分闭式解与 Hessian 结构可视化
- **[SteepGS](https://arxiv.org/abs/2505.05587)**：二阶泰勒展开导出鞍点分裂矩阵 $\boldsymbol{S}^{(i)}$ 负特征值充要条件与最优二分位移闭式解。
- **[3DGS²](https://arxiv.org/abs/2501.13975)**：画出全局与局部 Hessian 稀疏对角尖峰热力图，证伪全局拟二阶耦合假设。

### 范式 2：代数权重约消、雅可比奇异性与局部仿射共面证明（图形学/TPAMI 王牌）
- **[PGSR](https://arxiv.org/abs/2406.06521) (TVCG'25)**：证明平面距离 $\bm{\mathcal{D}}$ 除以渲染法向投影 $\bm{N}(\bm{p})\bm{K}^{-1}\tilde{\bm{p}}$ 可在分子分母**解析约消小于 1 的累积不透明度权重**，彻底根除半透明边界深度低估，并配 GT 深度监督下“红雾点云 vs 刀锋绿墙”受控玩具实验（Fig. 3b）。
- **[RaDe-GS](https://arxiv.org/abs/2406.01467) (TOG'26)**：证明透视相机空间中的弯曲射线-高斯峰值交集面，在变换到光线方向恒为 $\mathbf{v}'=(0,0,1)^\top$ 的 EWA 局部仿射射线空间后，首项恒等约消为精确线性平面 $d = z_c + \mathbf{p}(\Delta u, \Delta v)^\top$。
- **[Video4DGen](https://arxiv.org/abs/2504.04153) (TPAMI'25)**：解析求导证明 2D 高斯面元贴合真实表面时切角 $\eta,\gamma\to 0$，导致法向密度曲率 $\mathcal{H}(\eta,\gamma)=\csc^2\eta+\csc^2\gamma\to\infty$，微小变形抖动即触发前后深度排序翻转闪烁，从而严密导出双分支有限厚度精修。

### 范式 3：方法节内嵌“先导负实验 / 极端双靶夹逼 / 开关微消融图”
- **[HAC++](https://arxiv.org/abs/2501.12255) (TPAMI'25)**：先测直接用哈希网格替换无序锚点特征掉 `0.56 dB`，从而导出“仅用于熵概率估计、解码即丢弃以保护渲染上限”。
- **[MoE-GS](https://arxiv.org/abs/2510.19210) / [MoDE](https://arxiv.org/abs/2607.08250) (TPAMI'26)**：并排竖立纯 2D 路由与纯 3D 路由两个次优靶子夹逼出三维特征泼溅二维残差路由，并证明多专家回传共享规范空间会产生梯度打架，必须实施**单向规范梯度阻断**。
- **[Street Gaussians](https://arxiv.org/html/2401.01339v3) / [Octree-GS](https://arxiv.org/html/2403.17898v2) / [DeSiRe-GS](https://arxiv.org/html/2411.11921v2)**：直接在方法小节内嵌单栏 `w/o Module vs w/ Module` 视觉微消融图（如去 4D SH 车壳伪影、去视角频率剪枝漫天悬浮物、去最小最大尺度正则化巨型椭球），当场完成五步闭环的眼见为实闭环。

### 范式 4：自定义量化诊断指标 + 前后叠加分布/频谱曲线
- **[Mini-Splatting2](https://arxiv.org/abs/2411.12788) (TPAMI'26)**：定义 KNN 归一化密度 $D_{\text{norm}}$ 与逆密度 $D_{\text{norm}}^{\text{inv}}$ 百分位曲线，直观展示基元空间均匀化。
- **[4DGS-1K](https://arxiv.org/abs/2503.16422)**：`Short-Lifespan` 占比与 `Active Ratio` 叠加分布图；**[FAGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bd57866e2a07b38651611d185cbf50a1-Abstract-Conference.html)**：核斜率 $\lambda$ 自发分化为 `3:2` 双峰演化图与轨迹 FFT 功率谱；**[StructGS](https://arxiv.org/abs/2503.06462) (TMM'25)**：`1k/2k/3k` 步各阶球谐系数方差归零诊断表；**[CoherentGS](https://arxiv.org/abs/2512.10369) (TCSVT'26)**：渲染图 2D FFT 频谱对齐图。

### 范式 5：“命题 -> 简化证明 -> 受控合成实验”三段式
- **[Group Training](https://arxiv.org/abs/2412.07608)**：提出不透明度主导提前终止命题，并在合成高斯场上固定其余属性单调扫描 $\mu_o$，实测渲染耗时下降 `40%`；**[StopThePop](https://arxiv.org/abs/2402.00525)**：用 2D 各向同性玩具算例一行算出 $t=\cos(\theta)\mu_y$，反证透视投影下不存在全局线性代理平面。

### 范式 6：同一训练模型“分量置零 / 反传前直出 / 逐层剥离”免重训解耦验证
- **[CRP-GS](https://arxiv.org/abs/2609.23005) (TIP'26)**：固定同一个训练好的模型不重训，分别将全局共享分支 $f_s$ 置零（暴露局部结构缺失）与仅用 $f_s$ 渲染（恢复全局低频粗几何），直接打开黑箱证明两路特征各司其职！
- **[Octree-GS](https://arxiv.org/abs/2403.17898) (TPAMI'25)**：将 `LOD 0 / LOD 1 / LOD 2` 各层锚点单独渲染，直观展示粗层抓低频结构、细层补高频纹理的分频累加机理。
- **[PaMoSplat](https://arxiv.org/abs/2605.10307) (TCSVT'26)**：放出**尚未执行当前帧任何 3DGS 反向传播、仅靠部件先验运动扭曲后的直接渲染图**（Fig. 8），展示其已高度贴合真值，直接解释为何每帧优化耗时能砍掉 `41%`。

### 范式 7：训练早期中间态、批次成熟度与梯度场空间可视化
- **[SteepGS](https://arxiv.org/abs/2505.05587)**（`1,000` 步长椅欠重建区精准选点 vs 原版 ADC 在清晰区盲目分裂 `4×`）；**[DropoutGS](https://arxiv.org/abs/2504.09491)**（像素梯度图验证全模型自监督优于 GT 监督）；**[CC-4DGS](https://arxiv.org/abs/2609.02184)**（抽样 $t=10, 97, 270$ 揭示单哈希随时间累积产生手臂双影）。
- **[Gaussian-LIC2](https://arxiv.org/abs/2507.04004) (IJRR'26)**：揭示原版 ADC 在增量 SLAM 中狂掉 `2 dB` 的**批次成熟度失配（Batch Maturity Mismatch）**根因——新插入未收敛高斯的天然大梯度被原版 ADC 误判为欠重建而疯狂分裂成漂浮物。

### 范式 8：渲染前三维空间归一化与“防 2D 作弊（Anti-Cheating）”取证
- **[StopThePop](https://arxiv.org/abs/2402.00525) (TOG'24)**：故意拿精确逐像素排序渲染器去渲染原版训好的 3DGS 权重，当场抓包原版利用排序跳变伪造高光的撕裂伪影（Fig. 4）。
- **[HUGSIM](https://arxiv.org/abs/2412.01718) (TPAMI'25)**：证明先体渲染再做 `2D Softmax` 允许后方背景把未归一化 logit 放大到 $10^3$ 掩盖前方悬浮错误高斯（零惩罚梯度作弊），改为 $\alpha$-blending **之前**对单高斯执行 **`3D Softmax`** 锁死单纯形 $[0,1]^S$，3D 语义 mIoU 飙升 `+10.3%`；并在 `20%` 框噪声下证明无运动学约束的逐帧位姿优化会靠扭曲内部形状欺骗 2D PSNR，反而令真实 3D 平移误差 $e_{\mathbf{t}}$ 恶化（`0.425 -> 0.612 m`）。

### 范式 9：潜表示物理/几何自发涌现可视化
- **[4DGS Journal](https://arxiv.org/abs/2412.20720)**（无光流监督下四维协方差自发涌现精准光流）；**[Shape of Motion](https://arxiv.org/abs/2407.13764)**（运动基系数 PCA 映射 RGB 自动分割刚体部件）；**[USplat4D](https://arxiv.org/abs/2510.12768)**（时空图谱聚类块对角矩阵）；**[GPS-Gaussian+](https://arxiv.org/abs/2411.11363)**（无掩码监督下 `Opacity Map` 自动置零双目遮挡离群点）。

### 范式 10：反向传播标量重参数化与局部齐次零训练等价转换
- **[Speedy-Splat](https://arxiv.org/abs/2412.00578)**：利用单调性将 PUP 的 $6\times 6$ 空间 Hessian 化简为反向传播现成标量梯度平方累积，显存瞬降 `36×`。
- **[FPGS](https://arxiv.org/abs/2503.09635) (IJCV'26)**：证明在单高斯局部齐次感受野下，二维 $3\times 3$ 卷积核激活值严格等价于权重按空间求和的 $1\times 1$ 线性层，从而将预训练 2D VGG 零训练数学等价转换为逐高斯 MLP。

### 范式 11：冷热帧/异步流水线算子拆解与“视觉收敛早于物理收敛”洞见
- **[CC-4DGS](https://arxiv.org/abs/2609.02184) (TVCG'26)**：分段柱状图拆解 $t=0$ 冷启动与 $t>0$ 稳态帧（`24.1 ms -> 0.8 ms`）；**[Hierarchical 3DGS](https://arxiv.org/abs/2406.12080) (TOG'24)**：6 阶段毫秒表证明树割更新 `cut/expand*` 每 2 帧异步执行不阻塞主渲染线程；**[Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868) (TVCG'26)**：证明早停时 RGB 渲染虽已逼真，但底层三维速度残差仍在持续下降（`visual convergence precedes physical convergence`）。
