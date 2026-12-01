# 动态 4DGS、自动驾驶街景与高斯 SLAM 顶刊写作专册

自动驾驶动态街景与城市级高斯 SLAM 同时涉及**极端深度跨度静态背景、平坦坡道地面、高速刚体车辆、关节非刚体行人/骑行者、无穷远天空、多相机自动曝光差异以及跨传感器时间戳失步**。若逐块堆砌极易写成杂乱工程流水账。本专册提炼自 [DriveSplat](https://arxiv.org/abs/2508.15376) (TCSVT'26)、[HUGSIM](https://arxiv.org/abs/2412.01718) (TPAMI'25)、[LiHi-GS](https://arxiv.org/abs/2412.15447) (RA-L'25)、[VINGS-Mono](https://arxiv.org/abs/2501.08286) (T-RO'25)、[Gaussian-LIC2](https://arxiv.org/abs/2507.04004) (IJRR'26)、[PVG Journal](https://arxiv.org/abs/2311.18561) (IJCV'26) 与 [EVolSplat4D](https://arxiv.org/abs/2601.15951) (IJCV'26) 的 `.tex` 源码，提供一套可直接落地的顶刊级数学形式化、主表拆分、防杠消融与视觉规范。

## 目录
1. 城市场景六大物理要素的优雅统一形式化（拒绝平行拼凑）
2. 主流街景与动态 4DGS 基线群的一句话机制划界表
3. 街景主表与三级评测矩阵（全图/前景子集 + 插值/变道外推 + LPIPS 铁律）
4. 审稿人必问的 4 类街景防杠消融与去特权防御实验
5. 街景专属插图体系与三段式图注范本

---

## 1. 城市场景六大物理要素的优雅统一形式化（拒绝平行拼凑）

高水平顶刊绝不为背景、车辆、行人各写一套冗余渲染方程，而是**在局部空间分别建模几何与运动，最后用一行集合并集送入同一个光栅化算子** $\mathbf{G}(t) = (\bigcup_{k=1}^K \mathbf{G}_{\text{act}}^k(t)) \cup \mathbf{G}_{\text{bg}}$：

### 要素 1：坐标系显式锚定（方法章首段三句话锁死）
- **单目/多目视觉街景**（[HUGSIM](https://arxiv.org/abs/2412.01718) `§3.1`）：世界系 $\{W\}$ 原点固定在序列首帧正前视相机中心，遵循 OpenCV 轴向约定（$x$-右，$y$-下，$z$-前）；动态实例基元定义在以 3D 框中心为原点的局部规范坐标系 $\{O_k\}$ 中。
- **多传感器紧耦合系统**（[Gaussian-LIC2](https://arxiv.org/abs/2507.04004) `Tab. 5`）：前置符号表采用 Craig 左上下角标 `${}^W_C\mathbf{T}(t) = {}^W_I\mathbf{T}(t){}^I_C\mathbf{T} \in \mathit{SE}(3)$`，任意微秒时刻位姿统一由累积 B 样条轨迹查询。

### 要素 2：静态大跨度背景（软边界多尺度 LOD）与坡道自适应地面约束
- **PCA 近/中/远场软门控**（[DriveSplat](https://arxiv.org/abs/2508.15376) Eq. 7–11）：沿静态点云主方向投影得标量距离 $z_i$，用双 Sigmoid 差构造无硬接缝的可学习软归属权重：
  $$w_{i,r} = \sigma\!\left(\frac{z_i - \tau_{r-1}}{\ell_r}\right) - \sigma\!\left(\frac{z_i - \tau_r}{\ell_r}\right), \quad r \in \{\text{near}, \text{mid}, \text{far}\}$$
- **局部窗口地面高度方差损失**（[HUGSIM](https://arxiv.org/abs/2412.01718) Eq. 4 & 15）：拒绝全局单平面假设（遇上下坡即崩），锁定地面高斯法向与垂直扁平尺度，仅在局部纵向窗口 $\Delta z$ 内惩罚高度方差 $\mathcal{L}_{\text{ground}} = \frac{1}{N-1}\sum_{z_i-z_0<\Delta z}(\mu_{y_i}^{\text{cam}} - \bar{\mu}_y^{\text{cam}})^2$，根治变道时白色车道线波浪扭曲。

### 要素 3：刚体车辆与非刚体行人/骑行者的“先刚后柔”统一分解
- **全局刚体基底 + 运动学平滑**：所有动态目标共享局部框到世界系的刚体变换 $\boldsymbol{\mu}_w(t) = \mathbf{R}_t\boldsymbol{\mu}_o + \mathbf{t}_t$。为防止带噪 3D 检测框在逐帧光度优化中抖动发散，对车辆轨迹施加非完整单轮运动学约束 $\mathcal{L}_{\text{uni}}$（耦合线速度 $v_t$ 与角速度 $\omega_t$，见 [HUGSIM](https://arxiv.org/abs/2412.01718) Eq. 17）。
- **非刚体残差叠加层（锚点/交叉注意力引导）**：行人/骑行者在对齐全局框位姿后，**不在百万级高斯上逐点裸跑自由 MLP**（易在稀疏前视下撕裂未观测侧面），而是通过稀疏运动锚点流或轻量引导交叉注意力（Cross-Attention / AnchorFlow，见 [DriveSplat](https://arxiv.org/abs/2508.15376) Eq. 12–13）预测局部非刚体形变 $(\Delta\boldsymbol{\mu}_o(t), \Delta\mathbf{q}_o(t))$ 与时变外观。此时**刚体车辆天然成为非刚体残差为零的特例**，数学形式极度干净！
- **门控与语义的渲染前 3D 归一化铁律**：若引入动静门控或语义通道，务必在 $\alpha$-blending **之前**于 3D 基元空间完成归一化（如 `3D Softmax`，见 [HUGSIM](https://arxiv.org/abs/2412.01718) `§3.3`），堵死后方背景靠放大 logit 或颜色遮盖前方悬浮错误高斯的作弊通道。

### 要素 4：无穷远天空立方体贴图（两行公式彻底消灭远景巨型漂浮片）
- 采用 [PVG Journal](https://arxiv.org/abs/2311.18561) 与 [LiHi-GS](https://arxiv.org/abs/2412.15447) 标准写法：以像素累积不透明度 $O = \sum_i T_i\alpha_i$ 的剩余透射率合成仅依赖视线方向 $\mathbf{d}$ 的环境贴图 $C_{\text{final}} = C_{\text{gs}} + (1 - O)f_{\text{sky}}(\mathbf{d})$，配合天空掩码处不透明度压制项 $\mathcal{L}_{\text{sky}}$。

### 要素 5：多相机环视自动曝光仿射补偿（`+0.41 ms` 消除跨相机接缝色差）
- Waymo 5 相机 / nuScenes 6 相机各自独立自动曝光，强行光度监督会在视野交界处催生彩色雾状漂浮物。用轻量外参编码映射每帧相机专属 $3\times 3$ 仿射变换 $\tilde{\mathbf{C}} = \mathbf{A}\mathbf{C} + \mathbf{b}$（[HUGSIM](https://arxiv.org/abs/2412.01718) Eq. 6，仅增 `0.41 ms` 却稳涨 `+0.34 dB`）。

### 要素 6：高速工况跨传感器时间失步解耦
- 时速 $100\text{ km/h}$ 下相机与旋转 LiDAR 仅 `30 ms` 相位差即可造成移动车辆 **`0.8 m`** 空间错位！将同一动态实例位姿解耦为共享规范几何的双模态位姿 $(T_{\text{cam}}^k, T_{\text{lidar}}^k)$（[LiHi-GS](https://arxiv.org/abs/2412.15447) `§III-C4`，拿掉掉 `1.14 dB`）。

---

## 2. 主流街景与动态 4DGS 基线群的一句话机制划界表

写 Related Work 或主表分析时，按以下精准机制坐标评价竞品：

| 基线方法 | 出处链接 | 一句话肯定贡献 + 一针见血点破机制边界 |
| :--- | :--- | :--- |
| **PVG** | [IJCV'26](https://arxiv.org/abs/2311.18561) | 免 3D 框周期振动统一建模，但依赖预设周期长度 $l$，难解耦长程非周期运动与实例级操控。 |
| **S3Gaussian** | [arXiv'24](https://arxiv.org/abs/2405.20323) | 自监督时空 HexPlane 分解动静场景，但密集多平面网格查询开销重且缺乏实例刚性拓扑保护。 |
| **Street Gaussians** | [ECCV'24](https://arxiv.org/abs/2401.01339) | 可优化 3D 框 + 4D 球谐高效重建刚体车辆，但**完全忽略非刚体行人/骑行者**，且框噪声大时易漂移。 |
| **HUGS / HUGSIM** | [CVPR'24](https://arxiv.org/abs/2403.12722) / [TPAMI'25](https://arxiv.org/abs/2412.01718) | 引入单轮运动学平滑车辆轨迹并拓展闭环仿真，但对复杂关节非刚体行人的细粒度局部形变刻画有限。 |
| **OmniRe** | [ICLR'25](https://arxiv.org/abs/2408.16760) | 纳入车辆、行人与骑行者动态图，但行人分支高度依赖外部 SMPL 模板拟合（远距模糊遮挡街景易失配），且静态背景缺多尺度软 LOD。 |
| **DeSiRe-GS** | [CVPR'25](https://arxiv.org/abs/2411.11921) | 靠首阶段静态残差蒸馏免框 4D 运动掩码，但两阶段 5 万步优化使单场景训练耗时高达 2–3 小时。 |
| **EVolSplat4D** | [IJCV'26](https://arxiv.org/abs/2601.15951) | 秒级混合前馈重建近景体素、动态车辆与远景，侧重快速前馈初始化与微调，非刚体细粒度形变非其核心焦点。 |
| **DriveSplat** | [TCSVT'26](https://arxiv.org/abs/2508.15376) | 结合软边界背景 LOD 与两阶段 `AnchorFlow` 非刚体变形，在大视角横向偏移 `5m` 下仍受单侧观测限制。 |

---

## 3. 街景主表与三级评测矩阵（全图/前景子集 + 插值/变道外推 + LPIPS 铁律）

### 3.1 破解“85% 天空马路面积稀释动态增益”的三种主表排法
1. **全图 + 细分交通参与者多列展开（Waymo / DriveStudio 黄金标准）**：
   - 同表报告 `Full Image` 与 `Dynamic ROI / Vehicle / Pedestrian (/ Cyclist)`，当小样本消融（如 $N=4$ 场景）中单独某稀有类别样本过少时，在实验设置明确说明汇报 `Full Image + Dynamic ROI + Vehicle + Pedestrian` 以保证统计稳健性。
2. **把移动目标 `PSNR†` 提至最左第一列**（[LiHi-GS](https://arxiv.org/abs/2412.15447) Tab. 3 & 5）：让审稿人第一眼先撞见 `+3 ~ +6 dB` 的动态目标飞跃，再看全图均值。
3. **主表并列 `Recon` 与 `NVS` + 单设高密度非刚体专表 `PSNR*`**（[DriveSplat](https://arxiv.org/abs/2508.15376) Tab. 1 & 3）：用 `Recon -> NVS` 跌幅揭穿基线轨迹过拟合，用密集行人子集专表放大非刚体变形优势。

### 3.2 必补“无真值变道横向偏移外推（Lane-Shift Extrapolation）”
- 仅测每 10 帧抽 1 帧的原轨迹插值已不足以证明真三维几何！在测试集将相机横向平移 **`1m / 2m / 3m`（或 `5m`）**，汇报单帧分布 **`FID↓` / 无偏小样本 `KID↓`**（[HUGSIM](https://arxiv.org/abs/2412.01718)）与视频时序连贯性 **`FVD↓`**（[DriveSplat](https://arxiv.org/abs/2508.15376)）；甚至可拆分为 `Ego Lateral Shift`（检验背景与地面几何）与 `Actor Lateral Shift`（检验动态实例多面几何，见 [LiHi-GS](https://arxiv.org/abs/2412.15447) Tab. 4）。

### 3.3 街景评测公平性三大生死线（表注必写！）
1. **LPIPS 骨干网络严格锁死**：同一张街景图用 `AlexNet` 算出的 LPIPS 比 `VGG` 低 `0.04–0.08`！表注必须写明 `LPIPS uniformly adopts [VGG / AlexNet]`；若直接引用外部论文（如 OmniRe / DeSiRe-GS）公开分数，必须确保所运行的评估脚本在分辨率（如 `640×960` 前三目 vs 原生五目）、抽帧间隔（`every 10th frame`）及 LPIPS 骨干上与被引表列 **100% 逐列对齐，绝不混填 VGG 与 AlexNet**！
2. **跨库泛化互补验证**：主库用 Waymo 高动态序列（8 景或 12 景）打透多相机与非刚体细节，辅库配 KITTI / KITTI-MOT（如 `75% / 50%` 稀疏留出协议）或 PandaSet / nuScenes 验证跨传感器配置泛化。
3. **异常极值场景敏感度透明说明**：若个别极端传感器伪影场景拉偏均值，在汇报全集均值的同时可附带去极值敏感度均值或逐场景明细表（如 [CC-4DGS](https://arxiv.org/abs/2609.02184)），切忌暗中删场景冒充全集。

---

## 4. 审稿人必问的 4 类街景防杠消融与去特权防御实验

1. **变形/注意力架构“同底座原位替换（Module Swap）”消融**
   - 不要只对比 `w/o Deformation`（刚体框肯定糊）与 `Ours`！固定静态背景、损失函数与训练步数完全不变，在同一底座上横向对比：`Rigid Only` -> `3-Layer Actor MLP` -> `HexPlane / Deform-GS MLP` -> `Ours (Guided Attention / AnchorFlow)`，并**同表列出 `Full PSNR`、`Vehicle/Pedestrian PSNR`、`Train Time`、`Peak VRAM`、`#GS` 与 `FPS`**（对标 [DriveSplat](https://arxiv.org/abs/2508.15376) Tab. 9）。
2. **全图微幅波动 vs 动态子集大涨的“面积稀释归因”**
   - 当注意力或非刚体模块在全图仅涨 `0.15–0.35 dB` 而在 `Pedestrian / Dynamic ROI` 涨 `+1.2 ~ +2.6 dB` 时，主动用像素面积占比定量解释（行人与远车仅占全图 `<5%` 像素），将审稿注意力精准锚定在动态子集列与局部放大图上。
3. **3D 边界框分级加噪压力测试（粉碎“全靠精标 GT Box”质疑）**
   - 学习 [HUGSIM](https://arxiv.org/abs/2412.01718) Tab. 5：对输入 3D 框注入 `5% / 10% / 20%`（或平移 `0.25m/0.5m` + 偏航角 `5°/10°`）随机噪声，或换用现成 3D 检测跟踪器输出框，证明带时序/运动学约束的变形或位姿微调依然稳健收敛。
4. **去 LiDAR 特权初始化对比实验**
   - 若默认使用了 LiDAR 点云初始化，补一组仅用 `COLMAP SfM / DUSt3R / 单目度量深度` 初始化的对照行（[DriveSplat](https://arxiv.org/abs/2508.15376) Tab. 6），证明纯视觉输入下架构依然成立，且融合 LiDAR 进一步补齐近地面几何。

---

## 5. 街景专属插图体系与三段式图注范本

1. **跨相机环视全景三模态矩阵图**（[DriveSplat](https://arxiv.org/abs/2508.15376) Fig. 7）：通栏拼接 `Front-Left | Front | Front-Right` 三路相机的 `RGB + Rendered Depth + Surface Normal`，一眼打透跨相机曝光一致性与几何连续性。
2. **三大必框高频痛点部位**：
   - **高速移动车辆**：框选车轮辐条、车牌文字、后视镜与车底投地阴影（检验去重影与相机-LiDAR 同步）；
   - **非刚体行人与骑行者**：框选迈步双腿交叉处、摆动手臂与自行车轮（检验非刚体关节变形，对比刚体基线的双腿粘连模糊）；
   - **1m–3m 变道外推视角**：框选近处白色虚实车道线与远处高架路牌（检验地面平面度与远场 LOD）。
3. **动静分层与轨迹/门控诊断图**：并排渲染 `Full Scene | Static Background Only | Dynamic Actors Only | Depth / Optical Flow / Attention Gate Map`（[EVolSplat4D](https://arxiv.org/abs/2601.15951)、[HUGSIM](https://arxiv.org/abs/2412.01718)），证明动态演员没有残留进静态路面（无路面黑影残迹），也没有把静态树影卷入动态分支。
