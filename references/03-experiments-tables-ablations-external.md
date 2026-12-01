# 主实验、主表、防杠消融与外部防御实验设计手册

本手册基于 2024–2026 年 **56 篇 3DGS/4DGS 顶刊顶会论文**（含 38 篇顶刊 `.tex` 源码）归纳，解决“测哪些基准与硬指标、主表怎么排最有说服力、落后指标怎么体面化解、消融怎么防审稿人追问替代方案、外部防御实验做什么最加分”五大核心问题。

## 目录
1. 各子方向标准基准与顶刊必测指标速查表
2. 主表设计的 12 种高说服力版式
3. 落后指标与局部劣势的 9 种诚实化解法
4. 防杠消融实验的 10 种高阶架构（含同位置替代设计与 Oracle 上界）
5. 外部泛化与审稿防御矩阵（9 大核武器）

---

## 1. 各子方向标准基准与顶刊必测指标速查表

| 子方向 | 公认必测数据集（2024–2026 标准） | 必报画质 / 几何 / 时序指标 | 必报系统效率 / 资源账本指标 |
| :--- | :--- | :--- | :--- |
| **静态 NVS / 排序 / 层级大场景** | Mip-NeRF 360（9 景：5 外 4 内）、Tanks & Temples（2 景）、Deep Blending（2 景）；大场景加 BungeeNeRF / MatrixCity / 自采千米街景 | PSNR↑, SSIM↑, LPIPS↓；视角旋转防弹出加报 **`FLIP` / 光流扭曲 `FLIP_1, FLIP_7`↓**（[StopThePop](https://arxiv.org/abs/2402.00525)） | `#GS`（总点数与单帧活跃 `#GS(k)`）、`Peak Mem (GB)`、`Train Time`、`FPS`（及 6 阶段 CUDA `ms` 拆解） |
| **率失真压缩 / 量化编码** | Mip-NeRF 360、T&T、Deep Blending、Synthetic-NeRF、BungeeNeRF（须测 4–5 个 $\lambda$ 码率点） | PSNR↑, SSIM↑, LPIPS↓ + **PCHIP 重叠区间 `BD-rate (%)↓` 与 `BD-PSNR (dB)↑`**（[CRP-GS](https://arxiv.org/abs/2609.23005), [SALVQ](https://arxiv.org/abs/2509.13482)） | `Size (MB)`、**副信息占比 `Side Info (MB / %)`**、`Enc Time (s)`、`Dec Time (s)`、`FPS` |
| **表面网格与反射逆渲染** | DTU（15 景）、Tanks & Temples（6 景）；逆渲染加 Ref-NeRF / 透明折射与偏振基准 | Chamfer Distance `CD (mm)↓`、F1-score↑、法向 `MAE (°)↓`、Mesh-rendered NVS | `#Gaussians`、`#Vertices`、`Train Time`（突显相对 NeRF `>12h` 的 `100×` 加速） |
| **稀疏视角 / 去模糊 3DGS** | LLFF（3/6/9 视）、DTU（3 视）、Mip-NeRF360 稀疏划分、Deblur-NeRF / ExBluRF | PSNR↑, SSIM↑, LPIPS↓, `AVGE↓`；生成修复类必配渲染深度连续性与 2D FFT 频谱 | 训练耗时 vs **新视角单帧推理延迟**（反杀慢速扩散基线，见 [CoherentGS](https://arxiv.org/abs/2512.10369)） |
| **前馈泛化 3DGS / 动态人景** | RE10K、DL3DV、ScanNet++、THuman2.0 / DNA-Rendering；零样本测 ACID、DTU、T&T | PSNR↑, SSIM↑, LPIPS↓；几何 `AbsRel↓, δ1↑`；无位姿 `Pose AUC@5/10/20` | 拆分源视角编码 $T_{\text{src}}$ 与新视角渲染 $T_{\text{novel}}$（[GPS-Gaussian+](https://arxiv.org/abs/2411.11363)）、稠密视角显存峰值 |
| **多视角动态 4DGS / 体积视频** | N3DV / Plenoptic（6 景 300 帧）、Technicolor（5 景全分辨率）、ActorsHQ / DNA-Rendering | PSNR↑, `DSSIM₁ / DSSIM₂↓`（**脚注必写清公式口径**）, LPIPS↓, 视频流时序感知 **`VMAF↑`**（[DualGS](https://arxiv.org/abs/2409.08353)） | `Storage (MB 或 MB/frame)`、拆出形变场 vs 点云体积、`t=0` 冷启动 vs `t>0` 稳态毫秒、`Raster FPS` |
| **单目动态 4DGS / 部件跟踪** | DyCheck iPhone、Panoptic Sports、NVIDIA Dynamic、HyperNeRF、D-NeRF | 掩码 `mPSNR/mSSIM/mLPIPS` + **3D 跟踪 `MTE (cm)↓, Acc (δ)↑, Surv (%)↑`**（[PaMoSplat](https://arxiv.org/abs/2605.10307), [Shape of Motion](https://arxiv.org/abs/2407.13764)） | 每帧优化秒数、峰值训练显存、锚点/部件数与总高斯数比值 |
| **自动驾驶街景 4DGS & SLAM** | Waymo Open（含 OmniRe/NOTR 动态集）、KITTI / KITTI-360、nuScenes、PandaSet、TUM/Replica/Bonn | **全图 + 动态前景子集（`PSNR†` / Vehicle / Pedestrian）**、变道 **`1m/2m/3m/5m` `FID↓/FVD↓/KID↓`**、SLAM `ATE (cm)↓`、LiDAR `Mean/Med↓` | `Box / Dep.Sup.` 特权布尔列、`Track / Map / System FPS` 三级帧率、CPU/GPU 显存与 OOM 崩溃标注 |

---

## 2. 主表设计的 12 种高说服力版式

1. **同点数预算强制对齐版**（[SteepGS](https://arxiv.org/abs/2505.05587)、[MH-3DGS](https://arxiv.org/abs/2506.12945)）：保留满点原版 3DGS 作参考，将所有压缩/采样竞品的最大点数上限强制对齐到本文点数（如 `1.606M`），把多目标权衡转化为单目标绝对胜出。
2. **自建同骨干受控对照与“为对手赋能我方前置模块”版**（[GGS](https://arxiv.org/abs/2503.13272)、[Video4DGen](https://arxiv.org/abs/2504.04153)、[CC-4DGS](https://arxiv.org/abs/2609.02184)）：
   - 自训拿掉核心 3D 表示的 `Ours-No3D`（GGS）或单层中间体 `Anchor-3D-GS`（[Octree-GS](https://arxiv.org/abs/2403.17898)）；
   - **顶刊高公信力杀招**：把自家的初始化场或点云压缩插件公平装到最强对手身上，在主表增列 `SC-GS + our field init.`（Video4DGen）或 `Swift4D (+CCA)`（CC-4DGS），隔离核心模块净收益！
3. **一表双轨跨赛道对决版**（[AnySplat](https://arxiv.org/abs/2505.23716) `Sparse vs Dense` 分块；[EVolSplat4D](https://arxiv.org/abs/2601.15951) 同列 `Ours (0-iter, 1.3s)` 与 `Ours (1000-iter FT, 3m40s)`；[StructGS](https://arxiv.org/abs/2503.06462) 并列 `Ours (w/o MSRN)` 与 `Ours (Full)`）。
4. **数学无损层 + 有损冲刺层阶梯版**（[Speedy-Splat](https://arxiv.org/abs/2412.00578) 前两行标下划线 `Lossless` 零掉点提速 `1.99×`，后两行有损剪枝冲 `6.71×`）。
5. **独占能力 / 无特权监督布尔列锚定版**（[CDGS](https://arxiv.org/abs/2602.03538) 右侧加 `Budget Control (✓/✗)`；[GPS-Gaussian+](https://arxiv.org/abs/2411.11363) 加竖排 `\rotatebox{90}{Dep.Sup.}` 凸显免深度监督超越需真值深度的前作；[PVG Journal](https://arxiv.org/abs/2311.18561) 加 `Box (✓/✗)` 分隔有框与免框街景基线）。
6. **全域 / 高难动态子集双值或首列前置版**（[FreeTimeGS](https://arxiv.org/abs/2506.05348) 单元格填 `entire / dynamic`；**[LiHi-GS](https://arxiv.org/abs/2412.15447) 直接把移动车辆 `PSNR†` 放在全图 `PSNR` 左边第一列**，一眼放大 `+6.56 dB` 差距；[DriveSplat](https://arxiv.org/abs/2508.15376) 单开高行人密度序列 `PSNR*` 专表）。
7. **子阶段帧率剥离版**（[4DGS-1K](https://arxiv.org/abs/2503.16422) 拆 `Total FPS` 与 `Raster FPS`；[DenseSplat](https://arxiv.org/abs/2502.09111) 拆 `Track. FPS / Map. FPS / System FPS`）。
8. **多任务宽表缺省破局版**（[Shape of Motion](https://arxiv.org/abs/2407.13764) 与 [PaMoSplat](https://arxiv.org/abs/2605.10307) 同步汇报渲染 NVS 与 3D 点跟踪 `MTE/Acc/Surv`）。
9. **“同机统一复测区 vs 异构原文引用区”上下物理隔离版（[CC-4DGS](https://arxiv.org/abs/2609.02184) TVCG'26 典范）**：
   - 上半区放同台 RTX 4090 统一单步协议复测的基线（参与粗体/下划线排名）；下半区用 `\midrule` 隔开分辨率/流式假设不同的近期文献引用值，注明 *Reported values (heterogeneous settings; not re-run)* 且**不参与加粗排名**；或像 [Video4DGen](https://arxiv.org/abs/2504.04153) 并列 `FPS (reported / tested)`，彻底杜绝跨卡比帧率争议。
10. **多码率点主表 + PCHIP 公共区间 BD-rate 积分伴随表（[CRP-GS](https://arxiv.org/abs/2609.23005) & [SALVQ](https://arxiv.org/abs/2509.13482) TIP'26 铁律）**：
    - 压缩论文严禁只挑 1 个码率点！主表报 `lowrate / highrate`（附录全展开 4–5 个 $\lambda$），紧跟独立 BD-rate 表并在表注声明：**剔除受支配异常点 + 保形 PCHIP 插值 + 仅在重叠区间积分（无交集标 `--` 并从均值剔除）**。
11. **隐式 vs 显式阵营竖排分组 + 提取器隔离防御列版（[RaDe-GS](https://arxiv.org/abs/2406.01467) TOG'26 & [PGSR](https://arxiv.org/abs/2406.06521) TVCG'25）**：
    - 左侧 `\rotatebox{90}` 区隔 `Implicit (>12h)` 与 `Explicit (5–30m)`；当默认 TSDF 受限于体素分辨率时，同表增列嫁接对手四面体提取器的 $\text{Our}^\sharp$，精准隔离下游网格提取器瓶颈。
12. **训练集重建（Recon）与留出帧插值（NVS）并排照妖镜版（[DriveSplat](https://arxiv.org/abs/2508.15376) TCSVT'26）**：
    - 同表并列 `Reconstruction` 与 `NVS`，直观暴露基线在训练帧高达 `35.15 dB` 却在测试帧暴跌 `-4.91 dB` 的轨迹过拟合，凸显本文 `-1.58 dB` 的强泛化性。

---

## 3. 落后指标与局部劣势的 9 种诚实化解法

**绝对红线**：表内只要有任何一项指标落后，严禁在正文写 `"outperforms all baselines across all metrics"`！按机理选用以下 9 种顶刊话术：

1. **回归主目标边界法**（[GGS](https://arxiv.org/abs/2503.13272)）：坦承双视角内插略逊于回归基线，指明其不支持本文主攻的大基线外推。
2. **对齐额外特权监督条件法**（[GGS](https://arxiv.org/abs/2503.13272)、[MoSca](https://arxiv.org/abs/2405.17421)、[GPS-Gaussian+](https://arxiv.org/abs/2411.11363)）：指明用 DUSt3R / 真值深度 / GT 内参的对手应对标我方加同级先验的变体。
3. **数据集难度饱和或无纹理边界定界法**（[MILo](https://arxiv.org/abs/2506.24096)、[Mini-Splatting2](https://arxiv.org/abs/2411.12788) TPAMI'26）：如 `Mini-Splatting2` 在讨论章主动指出大面白墙无纹理区原本只需少量扁平大高斯，强推空间均匀分布会略降测试 PSNR，坦然划清理论假设的自然边界。
4. **深挖数据集硬件底层瑕疵法**（[GraphiXS](https://arxiv.org/abs/2601.19843)）：查明 N3DV `Coffee Martini` 第 13 号相机硬件帧级失步，解释显式轨迹忠实响应失步而隐式低频网格钝感。
5. **剖面图 / 深度连续性戳破 2D 指标盲区法**（[MILo](https://arxiv.org/abs/2506.24096)、[CoherentGS](https://arxiv.org/abs/2512.10369)）：当 2D 扩散修复基线在单帧 LPIPS 接近时，放出渲染深度图（Fig. 15）揭露其满屏散斑噪声与跨视角几何跳变。
6. **揭露对手“靠物理缺陷或静止画面刷分”法（TOG / IJCV 杀招）**：
   - [StopThePop](https://arxiv.org/abs/2402.00525) 解释静态 PSNR 低 `0.3 dB` 是因为原版 3DGS 利用旋转排序翻转去过拟合测试视角高光；[TransparentGS](https://arxiv.org/abs/2504.18768) 指出对手高阶球谐强拟合折射致法向全毁；
   - [Efficient4D](https://arxiv.org/abs/2401.08742) 指出对手 `CLIP-T` 时序分虚高源于生成画面几乎静止不动（under-animated），而非大位移连贯运动。
7. **信息论冗余重叠辩证 + 离线/在线生命周期切割法（[SALVQ](https://arxiv.org/abs/2509.13482) TIP'26）**：
   - 解释强自回归熵模型底座（HAC++）增益小于简单底座（HAC）是因为两者消除的潜相关性部分重叠，反证“轻量熵模型 + SALVQ”最具部署性价比；同时指出多花的数十秒训练开销在资产离线制作时**仅发生一次**，而终端成千上万次解码与渲染零减速。
8. **“插值微降换外推 / 几何跟踪暴涨”辩证反转法（[HUGSIM](https://arxiv.org/abs/2412.01718) TPAMI'25、[PGSR](https://arxiv.org/abs/2406.06521) TVCG'25、[PaMoSplat](https://arxiv.org/abs/2605.10307) TCSVT'26）**：
   - 加入地面平面、多视角几何或部件刚度约束后，单轨迹插值 PSNR/SSIM 常微降 `0.2–0.5 dB`（因堵死了半透明漂浮物自由过拟合 2D 像素的通道），但网格 `F1`（`0.32 -> 0.52`）、3D 跟踪 `MTE`（`33.56 -> 1.94 cm`）或变道外推 `KID`（改善 `21.3%`）实现质的飞跃！
9. **逐场景正负全公开透明矩阵法（[CC-4DGS](https://arxiv.org/abs/2609.02184) TVCG'26）**：
   - 消融表不藏在均值后面，主动展开全部 6 个场景，坦承某模块在剧烈非刚体场景大涨 `+4.19 dB` 而在微运动场景微跌 `-0.57 dB`，审稿信任度拉满。

---

## 4. 防杠消融实验的 10 种高阶架构

**硬规则**：所有消融表建议同时带画质列、几何/动态子集列与效率资源列（`#GS / MB / FPS / Time`），并在括号内直标相对变化量（如 `5.73 MB (+22.7%)`，见 [CRP-GS](https://arxiv.org/abs/2609.23005)）。

1. **“单加有副作用、合体才闭环”的 2×2 交叉矩阵消融**（[MEGA](https://arxiv.org/abs/2410.13613) 形变×熵损失；[DropoutGS](https://arxiv.org/abs/2504.09491) RDR×ESS；[TransparentGS](https://arxiv.org/abs/2504.18768) Deferred×GaussProbe；[DualGS](https://arxiv.org/abs/2409.08353) `3 编码器 × 3 属性组` 9 格对角最优表）。
2. **反向消融（证明不多做无用功）**（[HAC++](https://arxiv.org/abs/2501.12255) 把上下文强加到缩放/偏移反掉点增耗时；[MEGA](https://arxiv.org/abs/2410.13613) 把正则强加给原版 4DGS 崩盘；[Relightable Avatars](https://arxiv.org/abs/2407.10707) 证预测额外旋转偏移无益）。
3. **直击核心卖点的反事实消融**（[MoSca](https://arxiv.org/abs/2405.17421) 设 `4/8-frame` 局部窗口；[GraphiXS](https://arxiv.org/abs/2601.19843) 设确定性 `W/O Stochasticity`；[PVG Journal](https://arxiv.org/abs/2311.18561) 扫周期长度两端极限 $l=0$ 静态与 $l=\infty$ 匀速直线）。
4. **多特征复合打分的宏/微双层剥离表**（[CDGS](https://arxiv.org/abs/2602.03538) 在双数据集逐一剥离 8 个子项）。
5. **“训练拟合微降 vs 测试泛化大涨”双栏对照表**（[4DGS Journal](https://arxiv.org/abs/2412.20720) Table 9、[PVG Journal](https://arxiv.org/abs/2311.18561) Table 3）。
6. **跨多数据集固定超参宽高原（Broad Plateau）扫描表/图**（[PolGS++](https://arxiv.org/abs/2603.10801) Table 5 横跨 3 个数据集扫同一组阈值；[USplat4D](https://arxiv.org/abs/2510.12768) 保留主基线水平参考线）。
7. **同位置竞争替代设计正面 PK（Alternative Design Comparison — IEEE/TPAMI 必查！）**
   - 只做 `w/o Module` 只能证明“有比没有好”，必须固定其余管线不变，在**同一槽位换入 2–3 种常见替代方案**：
     - [CRP-GS](https://arxiv.org/abs/2609.23005) (TIP'26)：特征相似连接 `COHS` vs `Distance Link`（欧氏最近邻连接甚至比 `No Link` 还差！） vs `Random Link`。
     - [SALVQ](https://arxiv.org/abs/2509.13482) (TIP'26)：场景自适应格点 `SALVQ` vs 数学界 8 维最优球堆积固定格点 `E8 LVQ`；`SALVQ-VBR` vs `USQ-VBR`。
     - [CoherentGS](https://arxiv.org/abs/2512.10369) (TCSVT'26)：带通轨迹探索 `SACN` vs `Linear interpolation`（过保守信息少） vs `Ellipse sampling`（过激进出盲区生幻觉）。
     - [Mini-Splatting2](https://arxiv.org/abs/2411.12788) (TPAMI'26)：最大混合权重判据 $w_{i_{\max}}$ vs `Random / Opacity / ∑w_i`；[Hyper-3DG](https://arxiv.org/abs/2403.09236) (IJCV'25)：超图 `HGNN` vs 普通图卷积 `GCN`。
     - [DriveSplat](https://arxiv.org/abs/2508.15376) (TCSVT'26)：两阶段 `AnchorFlow` vs 逐高斯 `Deform-GS` MLP vs 外部 `SMPL` 骨架（同报非刚体 PSNR 与 FPS）。
8. **构造 `Oracle` 理想上界锚点行（[PolGS++](https://arxiv.org/abs/2603.10801) IJCV'26 典范）**
   - 当你提出轻量光栅化近似模块替代昂贵光线追踪时，用真值几何构造一行 `SDF-oracle ray-traced mask` 上界，证明你的近似模块与其仅差 `0.11° MAE`，封死上限质疑。
9. **免重训纯渲染器消融 & 砍步数同耗时受控消融**
   - 系统/算子参数在**同一个预训练模型权重（no retraining）**上扫描以剥离训练随机噪声（[StopThePop](https://arxiv.org/abs/2402.00525) Fig. 11）；若每步训练略慢 `10%`，专门补一张把训练步数从 `30k` 砍到 `27k` 使总秒数短于基线仍净赢 `-8.97%` BD-rate 的公平表（[SALVQ](https://arxiv.org/abs/2509.13482) Table VIII）。
10. **参数组“留一准入（Admitting Groups）”与极值过拟合拐点解释**
    - 先冻结某组参数训收敛再放开观察残差二次下降（[Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868) Fig. 22）；主动展示超参推到极端（如全程 `18K` 步开启遮挡裁剪或 `500` 根骨骼）因训练视角过拟合而回落的拐点（[Mini-Splatting2](https://arxiv.org/abs/2411.12788) `§6.F`）。

---

## 5. 外部泛化与审稿防御矩阵（9 大核武器）

1. **跨底座即插即用“升级竞争对手”**（[VCGS-SLAM](https://arxiv.org/abs/2403.11247) 为 3 个 SLAM 底座逐一配灰底 `+Ours` 行；[Octree-GS](https://arxiv.org/abs/2403.17898) 迁移至 `2D-GS / 3D-GS / Scaffold-GS`；[GraphiXS](https://arxiv.org/abs/2601.19843) 升级 `FreeTimeGS`）。
2. **传感器与前端大模型去特权解耦实验**（[DriveSplat](https://arxiv.org/abs/2508.15376) 纯 `SfM` 初始化照超基线；[EVolSplat4D](https://arxiv.org/abs/2601.15951) 换纯单目 `Metric3D`；[PaMoSplat](https://arxiv.org/abs/2605.10307) 换 `SAM2 / SEA-RAFT / Noisy RAFT` 指标稳健）。
3. **分级噪声注入压力测试（含揭示朴素优化反恶化）**（[HUGSIM](https://arxiv.org/abs/2412.01718) 注入 `5%/10%/20%` 3D 框噪声，同报 PSNR 与位姿误差 $e_{\mathbf{R}}, e_{\mathbf{t}}$；[GraphiXS](https://arxiv.org/abs/2601.19843) 五级丢相机/降帧率/异步破坏矩阵）。
4. **20% 低预算打折与 5 次重训极值防御（`Min > Baseline Max`）**（[MoE-GS](https://arxiv.org/abs/2510.19210) & [MoDE](https://arxiv.org/abs/2607.08250) TPAMI'26）。
5. **长序列时序扩展压力测试**（[CC-4DGS](https://arxiv.org/abs/2609.02184) TVCG'26 从标准 `300` 帧一路压测 `600 / 900 / 1200` 帧，证明体积与帧率恒定不崩）。
6. **针对公开基准盲区自建高难子集或角度分桶**（[FreeTimeGS](https://arxiv.org/abs/2506.05348) 高速 `SelfCap`；[USplat4D](https://arxiv.org/abs/2510.12768) 按 `(0°,60°]/(60°,120°]/(120°,180°]` 分桶；[Gaussian-LIC2](https://arxiv.org/abs/2507.04004) 实采偏离建图轨迹的 `Out-of-Sequence` 真值测试路线）。
7. **跨端边缘硬件与 VR 头显端到端真机延迟实测**（[VCGS-SLAM](https://arxiv.org/abs/2403.11247) Jetson AGX Orin；[CDGS](https://arxiv.org/abs/2602.03538) iPad M2 / iPhone A15；[VRGaussianAvatar](https://arxiv.org/abs/2602.01674) Quest 3 五阶段毫秒延迟表 + 拉丁方用户研究）。
8. **显存崩溃必要性脚注（Survival Necessity）**（[LiHi-GS](https://arxiv.org/abs/2412.15447) Table 1 脚注写明关掉 2D 尺度补偿导致显存指数暴涨中途 OOM 崩溃，证明模块乃系统存活刚需）。
9. **副产物与下游编辑/仿真零成本解锁**（实例级换车/变道、动静分离、物理流体加障碍物交互重仿真、开放词汇 4D 分割）。
