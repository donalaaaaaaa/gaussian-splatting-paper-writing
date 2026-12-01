# 标题、关键词、摘要、引言与相关工作写作规范

本手册基于 2024–2026 年 **56 篇 3DGS/4DGS 顶刊顶会论文**（含 38 篇 IEEE TPAMI、IJCV、ACM TOG、IEEE TVCG、TIP/TMM/TCSVT、T-RO/IJRR/RA-L 论文 `.tex` 源码）归纳，拆解论文开篇五要素（Title、Index Terms、Abstract、Introduction、Related Work）的实战结构与句法工程。

## 目录
1. 标题设计：11 种顶会顶刊高频公式
2. 期刊专属：Index Terms / Keywords 四层漏斗编排法
3. 摘要工程：期刊词数红线、三类数字策略与 6 套逐句骨架
4. 引言设计：5 段式推进、8 种痛点实证武器与前置权衡表
5. 贡献列表写法与 "First" 声明安全边界
6. 相关工作：三维正交分类轴与机制级划界

---

## 1. 标题设计：11 种顶会顶刊高频公式

读者与副主编（AE）应在读完标题的 3 秒内获知**任务赛道、输入/物理约束条件与核心算子切口**。除顶会通用公式外，各大顶刊有极鲜明的命名偏好：

1. **缩写名 + 机制/动作 + 输入/目标条件（最主流通用型）**
   - 公式：`[Name]: [动作/技术范式] for/from/with/via [输入约束或核心卖点]`
   - 实例：
     - [AnySplat](https://arxiv.org/abs/2505.23716) (*ACM TOG'25*): `AnySplat: Feed-forward 3D Gaussian Splatting from Unconstrained Views`
     - [MILo](https://arxiv.org/abs/2506.24096) (*ACM TOG'25*): `MILo: Mesh-In-the-Loop Gaussian Splatting for Detailed and Efficient Surface Reconstruction`
     - [PGSR](https://arxiv.org/abs/2406.06521) (*IEEE TVCG'25*): `PGSR: Planar-based Gaussian Splatting for Efficient and High-Fidelity Surface Reconstruction`
     - [PaMoSplat](https://arxiv.org/abs/2605.10307) (*IEEE TCSVT'26*): `PaMoSplat: Part-Aware Motion-Guided Gaussian Splatting for Dynamic Scene Reconstruction`
   - 技巧：缩写尽量自带画面或算子音节嵌合（`MILo` = Mesh-In-the-Loop，`GraphiXS` 谐音 Graphics，`3DGS²` 双关二阶收敛，`RaDe-GS` = **Ra**sterizing **De**pth）。

2. **极限数字里程碑领衔（压缩/实时渲染杀手锏）**
   - 公式：`[极限数字指标] + [基座表示] for [任务]` 或 `[Name++]: Towards [倍数里程碑] of [表示]`
   - 实例：
     - [4DGS-1K](https://arxiv.org/abs/2503.16422) (*NeurIPS'25*): `1000+ FPS 4D Gaussian Splatting for Dynamic Scene Rendering`
     - [HAC++](https://arxiv.org/abs/2501.12255) (*IEEE TPAMI'25*): `HAC++: Towards 100X Compression of 3D Gaussian Splatting`

3. **头韵/对仗双支路并置型（双模块协同去冗余/压缩）**
   - 公式：`[Name]: [支路 A] and [支路 B] for [系统目标]`
   - 实例：
     - [Speedy-Splat](https://arxiv.org/abs/2412.00578) (*CVPR'25*): `Speedy-Splat: Fast 3D Gaussian Splatting with Sparse Pixels and Sparse Primitives`（三组 `Sp-` 头韵）
     - [CC-4DGS](https://arxiv.org/abs/2609.02184) (*IEEE TVCG'26*): `CC-4DGS: Computational Deformation and Point-Cloud Compression for Storage-Efficient Dynamic Gaussian Splatting`
     - [StructGS](https://arxiv.org/abs/2503.06462) (*IEEE TMM'25*): `StructGS: Adaptive Spherical Harmonics and Rendering Enhancements for Superior 3D Gaussian Splatting`

4. **主张宣言 / 因果破题式（适合揭示被忽视维度或复合恶性循环）**
   - 公式：`[核心维度] Matters in [表示] for [任务]` 或 `Breaking the Vicious Cycle: [性质] 3DGS From [退化 A] and [退化 B]`
   - 实例：
     - [USplat4D](https://arxiv.org/abs/2510.12768) (*ICLR'26*): `Uncertainty Matters in Dynamic Gaussian Splatting for Monocular 4D Reconstruction`
     - [CoherentGS](https://arxiv.org/abs/2512.10369) (*IEEE TCSVT'26*): `Breaking the Vicious Cycle: Coherent 3D Gaussian Splatting From Sparse and Motion-Blurred Views`

5. **理论透镜 / 跨学科母体直述式（理论优化与采样风）**
   - 公式：`[数学优化/统计采样/频域理论名] for [目标性质] [表示]`
   - 实例：[SteepGS](https://arxiv.org/abs/2505.05587) (*CVPR'25*), [MH-3DGS](https://arxiv.org/abs/2506.12945) (*NeurIPS'25*), [FAGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bd57866e2a07b38651611d185cbf50a1-Abstract-Conference.html) (*ICLR'26*), [CDGS](https://arxiv.org/abs/2602.03538) (*IEEE Trans.'26*)。

6. **ACM TOG 图形学管线原语动词化 / 祈使破局式（图形学顶刊标志）**
   - 拒绝空泛的 *Universal / Omni*，2 秒内点破改写了渲染管线哪个几何/光学近似环节：
   - 实例：
     - [StopThePop](https://arxiv.org/abs/2402.00525) (*ACM TOG'24*): `StopThePop: Sorted Gaussian Splatting for View-Consistent Real-time Rendering`（祈使痛点 + 排序解法）
     - [RaDe-GS](https://arxiv.org/abs/2406.01467) (*ACM TOG'26*): `RaDe-GS: Rasterizing Depth in Gaussian Splatting`（将传统仅能靠慢速光线追踪的精确深度强拉回快路径光栅化）
     - [Hierarchical 3DGS](https://arxiv.org/abs/2406.12080) (*ACM TOG'24*): `A Hierarchical 3D Gaussian Representation for Real-Time Rendering of Very Large Datasets`（奠基性底层数据结构故意不用缩写，用不定冠词 `A ... Representation` 立教科书地位）

7. **IEEE TPAMI 设计空间定界 / 双模态互增强式（TPAMI 升格利器）**
   - 公式：`On the Design of [机制范式] for [核心任务]` 或 `[Name]: Enhancing [模态 A] and [模态 B] through [双向原则]`
   - 实例：
     - [MoDE](https://arxiv.org/abs/2607.08250) (*IEEE TPAMI'26*): `On the Design of Mixture-of-Experts for Dynamic Gaussian Splatting`（将 ICLR 单点模型升格为双约束下的设计空间通论）
     - [Video4DGen](https://arxiv.org/abs/2504.04153) (*IEEE TPAMI'25*): `Video4DGen: Enhancing Video and 4D Generation through Mutual Optimization`

8. **IEEE TIP 信号处理无缩写动名词直陈式（编码/量化最受编委青睐）**
   - 公式：`[Compressing / Improving] 3D Gaussian Splatting via/by [信号处理/信息论算子]`
   - 实例：
     - [CRP-GS](https://arxiv.org/abs/2609.23005) (*IEEE TIP'26*): `Compressing 3D Gaussian Splatting via Cross-Representation Priors`
     - [SALVQ](https://arxiv.org/abs/2509.13482) (*IEEE TIP'26*): `Improving 3D Gaussian Splatting Compression by Scene-Adaptive Lattice Vector Quantization`

9. **自动驾驶与机器人顶刊“传感器模态 × 细分场景尺度 × 核心机制”三重锚定式**
   - 在 10–14 个实词内明确亮出传感器特权/零特权与细分高难工况：
   - 实例：
     - [DriveSplat](https://arxiv.org/abs/2508.15376) (*IEEE TCSVT'26*): `DriveSplat: Unified Neural Gaussian Reconstruction for Dynamic Driving Scenes`
     - [LiHi-GS](https://arxiv.org/abs/2412.15447) (*IEEE RA-L'25*): `LiHi-GS: LiDAR-Supervised Gaussian Splatting for Highway Driving Scene Reconstruction`（强调 `LiDAR-Supervised` 切割仅做粗糙初始化的对手，锁定 `Highway` 200m+ 稀疏生态位）
     - [VINGS-Mono](https://arxiv.org/abs/2501.08286) (*IEEE T-RO'25*): `VINGS-Mono: Visual-Inertial Gaussian Splatting Monocular SLAM in Large Scenes`

10. **意象命名 + 最简输入定义（开拓联合任务）**
    - 实例：[Shape of Motion](https://arxiv.org/abs/2407.13764) (*ICCV'25*): `Shape of Motion: 4D Reconstruction from a Single Video`。

11. **会议转顶刊的四条命名演化路径**
    - **同任务纵深补强加 `+ / ++ / 2`**：`HAC -> HAC++` ([TPAMI'25](https://arxiv.org/abs/2501.12255))、`PolGS -> PolGS++` ([IJCV'26](https://arxiv.org/abs/2603.10801))、`GPS-Gaussian -> GPS-Gaussian+` ([TPAMI'25](https://arxiv.org/abs/2411.11363)，副标题同步将 `Human` 扩为 `Human-Scene`)、`Gaussian-LIC -> Gaussian-LIC2` ([IJRR'26](https://arxiv.org/abs/2507.04004))。
    - **任务升维嵌合新后缀**：`EVolSplat -> EVolSplat4D` ([IJCV'26](https://arxiv.org/abs/2601.15951))、`HUGS -> HUGSIM` ([TPAMI'25](https://arxiv.org/abs/2412.01718)，从街景重建升维为闭环仿真器)。
    - **底层表征换血改末字母**：ECCV'24 `FPRF` (NeRF) -> IJCV'26 `FPGS` ([DOI:10.1007/s11263-026-02764-9](https://doi.org/10.1007/s11263-026-02764-9))。
    - **剥离会议缩写升格为学术命题/系统全称**：如 `Mini-Splatting2` 在 [TPAMI'26](https://arxiv.org/abs/2411.12788) 删去标题缩写改为 `Efficient Scene Modeling via Structure-Aware and Region-Prioritized 3D Gaussians`（两个定语精准对应正文两大核心章节名！）；`Compact 3DGS SLAM` 在 [IJCV'26](https://arxiv.org/abs/2403.11247) 定稿为 `Voxelized 3D Gaussian Representation for Dense Visual SLAM on Embedded Vision System`。

---

## 2. 期刊专属：Index Terms / Keywords 四层漏斗编排法

CVPR/ICCV 无关键词，而 IEEE 全系列期刊（`\begin{IEEEkeywords}`）、Springer IJCV（`\keywords{}`）与 VGTC（`\keywords{}`）强制通过关键词匹配审稿人池与检索库。标准配置为 **4–6 个词组**，按以下四层漏斗排列：

1. **宿主学科/应用域**（锁定 AE 与审稿池）：如 `Autonomous driving`、`Visual Dense SLAM`、`Virtual reality`、`Fluid simulation`
2. **核心基元表示**：`3D Gaussian Splatting` 或 `4D Gaussian Splatting`
3. **目标视觉任务**：`Novel view synthesis`、`Surface reconstruction`、`Dynamic scene reconstruction`、`Motion deblurring`
4. **核心数学/信号算子与系统属性（1–2 个）**：如 `Lattice vector quantization`、`Context model`、`Entropy coding`、`Hash encoding`、`Stereoscopic rendering`、`Storage efficiency`

---

## 3. 摘要工程：期刊词数红线、三类数字策略与 6 套逐句骨架

### 3.1 各大顶刊摘要词数硬约束（源自 `.tex` 实测）
- **IEEE TPAMI / TIP / TMM / TCSVT / TVCG Regular (`IEEEtran`)**：投稿系统硬上限通常为 **150–250 词**，高分论文实测集中在 **170–230 词**（单段不分段，严禁出现 `[1]` 文献引用或未定义缩写）。注：TPAMI/TVCG `compsoc` 模板允许 **250–315 词**（如 [Video4DGen](https://arxiv.org/abs/2504.04153) 312 词）。
- **IEEE VR / ISMAR TVCG 特刊 (`vgtc`)**：首页需同时容纳标题、作者、摘要与跨栏 `\teaser{}`，摘要须精简至 **130–160 词**（如 [VRGaussianAvatar](https://arxiv.org/abs/2602.01674) 150 词）。
- **Springer IJCV (`svjour3 / sn-jnl`) 与 ACM TOG (`acmart`)**：**160–240 词**最紧凑有力。

### 3.2 三类量化数字投放策略（杜绝罗列小数点后两位 PSNR）

统计 56 篇论文可见，顶刊比顶会更忌讳在摘要里堆砌零碎分库 PSNR（如 `27.46 vs 27.60 dB`），分化为三种成熟策略：

1. **零数字概念与边界驱动型（超半数采用，含 TPAMI `MoDE`/`GPS-Gaussian+`/`Video4DGen`、TVCG `PGSR`/`Physics-Fluid 3DGS`、CVPR `FreeTimeGS` 等）**
   - 适用：新表示、多任务生成、开放物理系统，或跨 4–5 个异构基准难以用单一数字概括时。
   - 操作：摘要正文 **0 个实验数字**，全力把“旧范式结构性病灶 -> 机制破局 -> 性质跃迁（如免深度监督、开放流体拓扑可变）”写得锋利无比；将最炸裂的数字集中投放到首页 `Fig. 1` 图面与图注中。
2. **整数倍率 / 代表作具象耗时锚点型（压缩、加速与生成长文首选）**
   - 操作：只放 **1–3 个整数级结构/效率倍率**，或紧跟一个 `for example` 具象锚点：
     - [Mini-Splatting2](https://arxiv.org/abs/2411.12788) (TPAMI'26)：尾句仅放 `4× fewer Gaussians` 与 `3× training speedup`。
     - [Efficient4D](https://arxiv.org/abs/2401.08742) (IJCV'25)：先报 `10-fold increase in speed`，紧补一句 `for example, takes only 10 minutes to reconstruct a dynamic target, versus 120 minutes required by Consistent4D`。
     - [VINGS-Mono](https://arxiv.org/abs/2501.08286) (T-RO'25) / [HUGSIM](https://arxiv.org/abs/2412.01718) (TPAMI'25)：报系统工程规模量级（`up to 50 million Gaussian ellipsoids`、`70+ sequences and 400+ scenarios`）。
3. **跨场景稳健区间型（TVCG / TIP 存储与码率压缩首选）**
   - 操作：不挑最有利单场景报极端峰值，而是诚实报跨场景稳健落点区间（如 [CC-4DGS](https://arxiv.org/abs/2609.02184) 写 `reducing deformation storage to only 1--3 MB per scene and total storage to 20--30 MB`；[CRP-GS](https://arxiv.org/abs/2609.23005) 写平均节省约 `30%` 码率且单模型免重训）。

### 3.3 六套经过实战检验的摘要逐句骨架

#### 骨架 1：问题编号/五步信息论闭环式（适合压缩/去冗余，代表：[4DGS-1K](https://arxiv.org/abs/2503.16422)、[CRP-GS](https://arxiv.org/abs/2609.23005)、[SALVQ](https://arxiv.org/abs/2509.13482)）
1. **一级代价（20–30 词）**：`3DGS enables ... but incurs high storage/transmission costs due to dense primitives.`（零寒暄直入）
2. **二阶盲区立靶（25–45 词）**：肯定近期锚点/压缩方法削减了单元内冗余，`yet redundancy across [anchors/frames] remains unexploited`（或用 `(Q1)... (Q2)...` 编号定位）。
3. **统一准则总起（20–30 词）**：提出 `[Name]`，点明在什么优化目标下工作。
4. **双模块因果链（65–95 词）**：`First, we introduce [Module A] to [动作] -> [带来更低条件熵/几何对齐]. Second, we design [Module B] to [剥离低频共享特征/加速光栅化].`
5. **定量与部署红利闭环（25–40 词）**：跨基准省 `X%` BD-rate / 提速 `Y×`，并补刀工程附加红利（如缩放格点基实现单模型可变码率）。

#### 骨架 2：双路线夹逼交集式（适合前馈泛化/混合先验，代表：[AnySplat](https://arxiv.org/abs/2505.23716)、[GGS](https://arxiv.org/abs/2503.13272)、[EVolSplat4D](https://arxiv.org/abs/2601.15951)）
1. 任务价值与多目标张力 -> 2. 路线 A（逐场景优化）慢且赖位姿 -> 3. 路线 B（逐像素前馈/2D 扩散）稠密视角显存爆炸或跨视角几何撕裂 -> 4. 提出 `[Name]` 跳出耦合假设 -> 5. 几何编码与跨视角聚合机制 -> 6. 零样本与域内双赢。

#### 骨架 3：观察启发 + 主副补偿式（适合稀疏视角/训练正则，代表：[DropoutGS](https://arxiv.org/abs/2504.09491)、[MEGA](https://arxiv.org/abs/2410.13613)）
1. 受限条件下退化 -> 2. 重定性为欠定过拟合 -> 3. `"Interestingly, we observe that..."` -> 4. 主组件缓解主矛盾 -> 5. 补偿组件消除主组件副作用 -> 6. 多底座即插即用 SOTA。

#### 骨架 4：预期管理防误伤式（适合跨领域迁移架构，代表：[MoE-GS](https://arxiv.org/abs/2510.19210)、[Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868)）
- 从 LLM 迁移 MoE 时，第 3 句主动切割源领域省 FLOPs 预期（专为融合异质变形先验提画质，再用蒸馏控开销）；做开放流体时，第 2 句用 `closed systems (elastic solids)` vs `open systems (fluids where material enters/exits and topology changes freely)` 切割传统形变场适用边界。

#### 骨架 5：ACM TOG 第一性原理“消除作弊反获提速”四幕剧（适合图形学几何/光栅化重构，代表：[StopThePop](https://arxiv.org/abs/2402.00525)、[RaDe-GS](https://arxiv.org/abs/2406.01467)）
1. **刺破近似病灶**：3DGS 的高效依赖几何简化——如将三维核压为单一视图深度 $z$ 导致旋转弹出（popping），或强压 2D 面元折损复杂几何画质。
2. **封死朴素精确解退路**：精确逐像素排序或光线追踪计算代价高出百倍，无法实时。
3. **优雅几何/系统解法 + 防作弊洞察**：提出局部仿射平面深度或层级瓦片队列重排，同时阻止模型靠排序跳变“伪造（cheat）”视角高光。
4. **王炸反转收尾**：由于几何更真实，可用少 `50%` 的高斯保持同等画质与视角一致性，最终反比原版快 `1.6×`（附可点击代码链接）。

#### 骨架 6：自动驾驶/动态街景五句式对称闭环（代表：[DriveSplat](https://arxiv.org/abs/2508.15376)、[LiHi-GS](https://arxiv.org/abs/2412.15447)）
1. **共生工况冲突**：点破大跨度静态背景深度变化与刚体/非刚体交通参与者高速复杂运动的共存难题。
2. **既有双盲区**：指出前人或局限于低速纹理丰富城区、忽略非刚体行人，或仅将 LiDAR 当粗糙初始点云。
3. **对称双分支展开**：`For static backgrounds, we introduce [多尺度软边界 LOD]... For dynamic actors, we formulate [全局刚体位姿 + 两阶段锚点/注意力非刚体变形]...`
4. **传感器/物理耦合正则**：补充跨模态时间解耦、天空/地面几何或运动学平滑约束。
5. **多任务背书**：在 Waymo / KITTI / nuScenes 的重建、插值与变道外推上全面领先。

---

## 4. 引言设计：5 段式推进、8 种痛点实证武器与前置权衡表

### 4.1 标准 5 段演进节奏
1. **段 1（演进三代跳，控制在 6–8 行）**：应用价值 -> 传统网格/MVS 局限 -> NeRF 体渲染慢 -> 3DGS/4DGS 实时光栅化成为主流。
2. **段 2（精准立靶 + 硬核痛点证明）**：合并现有流派共性隐含假设，用下方 **8 种实证武器**之一现场立证。
3. **段 3（核心设问与洞察跃迁）**：用反问句或 `"Our key insight is two-fold..."` 亮出破局物理/数学原则。
4. **段 4（方法骨架地图，挂章节号）**：按数据流串起各子模块，每句末尾挂 `(Sec. 3.x)` 或 `(Sec. IV-B)`。
5. **段 5（实验纵深 + 贡献列表 [+ 顶刊 Delta 扩展段]）**。

### 4.2 顶刊顶会最认可的 8 种痛点证明武器（拒绝空口抱怨）

1. **Pilot 过拟合/超参崩塌曲线**（[DropoutGS](https://arxiv.org/abs/2504.09491) Fig. 1 训降测升分叉曲线；[Group Training](https://arxiv.org/abs/2412.07608) Fig. 2 剪枝阈值崩塌曲线）。
2. **结构性参数与字节记账法**（[MEGA](https://arxiv.org/abs/2410.13613) 指明 161 参数中 144 个为 4DSH 占 `89.4%`；[4DGS-1K](https://arxiv.org/abs/2503.16422) 指明每帧 `85%` 高斯不活跃）。
3. **算子级 CUDA Profiling 前置**（[Speedy-Splat](https://arxiv.org/abs/2412.00578) Table 1 拆解 `7.478 ms` 在 6 个核上的分布，证明包围盒松弛吃掉 90% 耗时）。
4. **优化鞍点/频谱冲突/反投影几何病灶图解**（[SteepGS](https://arxiv.org/abs/2505.05587) 鞍点负特征值；[FAGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bd57866e2a07b38651611d185cbf50a1-Abstract-Conference.html) 频谱拉扯；[DenseSplat](https://arxiv.org/abs/2502.09111) Fig. 2 像素反投影“近密远疏/远距误差/遮挡空洞”三联图；[PGSR](https://arxiv.org/abs/2406.06521) Fig. 2–3 深度弯曲偏置图）。
5. **三行范式演进对比图**（[Z-Order](https://arxiv.org/abs/2605.13465) `Pixel -> Voxel -> Z-order`；[SALVQ](https://arxiv.org/abs/2509.13482) Fig. 1 标出全行业都在卷熵模型却把中间量化器留作静态 USQ）。
6. **重审开源系统的定量冗余审计表（IJCV 杀招）**：[VCGS-SLAM](https://arxiv.org/abs/2403.11247) 在 `§2.1` 直接推导零均值高斯闭式 KL 散度，对 4 个主流 GS-SLAM 系统实测发现近半数高斯落在窄相似度带内（Table 1），用硬数据证明在线冗余远超离线原版 3DGS。
7. **大规模锚点相关性/特征流形统计诊断（IEEE TIP/TCSVT 杀招）**：[CRP-GS](https://arxiv.org/abs/2609.23005) 随机采 `10,000` 个锚点画距离-余弦相似度 CDF 曲线（Fig. 2），铁证跨越 50% 场景尺度仍存在强相关，推翻“空间邻近才相关”假设；[CoherentGS](https://arxiv.org/abs/2512.10369) Fig. 1 用 3 视角 t-SNE 散点图展示基线流形碎裂为孤立簇。
8. **引言前置范式权衡/能力矩阵小表（TPAMI / TOG 定坐标神器）**：
   - [MoDE](https://arxiv.org/abs/2607.08250) (TPAMI'26) 在引言放 `Table 1`（用 `○ / △ / ×` 评估单模型、后融合 MoE-GS 与规范融合 MoDE 在峰值质量、显存开销、单阶段训练上的权衡）；
   - [TransparentGS](https://arxiv.org/abs/2504.18768) (ACM TOG'25) 在第 2 页放 8 维 `\cmark / \xmark` 能力对比表（训练时长、实时性、折射、反射、近场间接光视差），未进实验章已完成降维打击。

---

## 5. 贡献列表写法与 "First" 声明安全边界

- **条数控制在 3–4 条**，推荐 `粗体短标题 + 完整动作收益陈述`：
  1. **认知/理论诊断或统一重构贡献**：将根因证明、闭式极值推导、设计空间定界或冗余统计发现单独列为第 1 条（极受 TPAMI/IJCV/TOG/NeurIPS 审稿人认可）。
  2. **核心技术模块（1–2 条）**：写清机制动作与可验证技术后果（如免深度监督、消除原子冲突、单模型多码率）。
  3. **系统落地/新基准/跨库验证贡献**：若有真机交互系统（[GPS-Gaussian+](https://arxiv.org/abs/2411.11363) Live-Demo、Jetson/iPad/Quest 3 实测）、新高速/闭环基准或跨 4–5 大数据集验证，单列末条。
- **"First" 声明分寸**：必须叠加严密前置限定词（如 `"the first monocular Gaussian SLAM method capable of operating in outdoor environments and supporting kilometer-scale scenes"` — [VINGS-Mono](https://arxiv.org/abs/2501.08286)），严禁裸写无边界的 `"the first fast 4DGS"`。

---

## 6. 相关工作：三维正交分类轴与机制级划界

切忌写成 `A proposed X. B proposed Y.` 编年体流水账：

1. **按“历史演进轴 + 当前竞争流派轴 + 跨学科引入工具轴”组织 3 个小节**：
   - 跨学科第 3 小节专门交代外部武器渊源并解释直接搬用的水土不服：如 [CC-4DGS](https://arxiv.org/abs/2609.02184) 引入推荐系统 `Deep Hash Embedding (DHE)`、[SALVQ](https://arxiv.org/abs/2509.13482) 综述图像压缩 `LVQ`、[VRGaussianAvatar](https://arxiv.org/abs/2602.01674) 综述虚拟具身感心理学文献、[SteepGS](https://arxiv.org/abs/2505.05587) 综述神经网络分裂理论。
2. **枚举同期最强对手后“提炼共性结构盲区”**（[Octree-GS](https://arxiv.org/abs/2403.17898) TPAMI 范式）：
   - 用 `1) Method A ..., but ...; 2) Method B ..., but ...; A common limitation across these methods is that [共性结构缺陷]. In contrast, [Ours] ...` 一网打尽同期工作而不显琐碎。
3. **正交兼容性友好声明**（防潜在作者审稿敌意）：
   - 对非直接冲突的加速、量化或底座工作主动补一句 `"orthogonal to our framework and can be combined for further gains"`（[Speedy-Splat](https://arxiv.org/abs/2412.00578)、[Efficient4D](https://arxiv.org/abs/2401.08742)）。
