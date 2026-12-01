# 顶刊伪代码（Algorithm）设计准则、6 大源码范式与可编译 LaTeX 模板库

在 CVPR/ICCV 8 页短文中，作者常因版面紧迫省略伪代码；但在 **IEEE TPAMI、IJCV、ACM TOG、IEEE TVCG、IEEE TIP/TMM/TCSVT、IEEE T-RO、IJRR** 等顶刊审稿中，伪代码是审稿人检验**系统控制流严谨性、离散算子可复现性与计算开销摊销机制**的核心窗口。本专册基于 38 篇顶刊 `.tex` 源码全量清点，给出**“何时坚决不放 vs 何时必放”的决策门控、6 类真实顶刊伪代码源码解剖及 3 套可直接复制编译的 LaTeX 模板**。

## 目录
1. 伪代码准入门控：为什么半数顶刊导言区加载了宏包却在正文删掉伪代码？
2. 六大顶刊源码级 `Algorithm` 实战范式拆解
3. 三套可直接复制编译的顶刊 LaTeX 伪代码模板（含复杂度脚注）
4. 伪代码完稿 8 项防翻车核查清单（含真实顶刊笔误警示）

---

## 1. 伪代码准入门控：为什么半数顶刊导言区加载了宏包却在正文删掉伪代码？

对 38 篇顶刊 `.tex` 源码的排查揭示了一个极具启发性的真相：诸如 [MoDE](https://arxiv.org/abs/2607.08250) (TPAMI'26)、[Efficient4D](https://arxiv.org/abs/2401.08742) (IJCV'25)、[PolGS++](https://arxiv.org/abs/2603.10801) (IJCV'26)、[PGSR](https://arxiv.org/abs/2406.06521) (TVCG'25) 在 `preamble` 中均加载了 `algorithm / algorithmic / algorithm2e`，但终稿正文**零调用**！

### 坚决不放伪代码的场景（防被批“凑版面注水”）
- 全模型只是**单次前馈张量映射**或**标准每步前向光栅化 + 3–4 项加权损失求和 + `loss.backward()`**，没有任何按迭代步切换的拓扑重构、缓存复用或几何分支。此时用编号公式链 + 带梯度阻断标识的 Pipeline 图远比伪代码优雅。

### 必须放置 `Algorithm 1` 的 5 大硬核触发条件
只要你的方法包含以下任一非平凡控制流，放置一块 **20–35 行单栏置顶 `[!t]`** 的紧凑伪代码会大幅提升审稿评分：
1. **分阶段/多周期训练生命周期状态机**（热身期 -> 渐进加密/激进克隆/深度重初始化 -> 后期交集保留采样与剪枝）；
2. **惰性拓扑刷新与跨步缓存复用**（如每 $\Delta N = 50$ 步重建一次超图/锚点根叶连接，中间 49 步复用旧拓扑以摊销开销）；
3. **离散图/树搜索、互斥集合维护或贪心堆筛选**（如保证单跳深度的互斥根叶配对、Z-Order 视角选择、关键帧回环子图融合）；
4. **底层几何求交极值核、光线步进提前终止或 CUDA 多级队列洗牌**；
5. **多传感器/大模型先验注入前的“失效熔断安全门（Safety Gate）”与 CPU–GPU 显存换页状态机**。

---

## 2. 六大顶刊源码级 `Algorithm` 实战范式拆解

### 范式 1：训练生命周期调度状态机 + `\Comment{Our ...}` 增量高亮（代表：[Mini-Splatting2](https://arxiv.org/abs/2411.12788) IEEE TPAMI'26）
- **核心痛点**：在原版 3DGS 训练循环上新增了遮挡剔除、模糊分裂、激进克隆、深度重初始化与交集采样 5 个动作，文字写出来极像零碎补丁。
- **源码解法（`tables/msv2_pipeline.tex`）**：不塞任何繁琐张量下标，外层按 `i < DensificationIteration` 二分“扩张期”与“精简期”，内层用自解释布尔谓词函数 `IsProgressiveIteration(i)`、`IsAggressiveIteration(i)` 组织分支，并在每行右侧用 **`\Comment{Our ...}` vs `\Comment{Split and Clone of 3DGS}`** 一眼划清继承算子与本文原创算子！

### 范式 2：父子双 `algorithm2e` 块 + 惰性拓扑缓存分支 + 正文按行号回指公式（代表：[Hyper-3DG](https://arxiv.org/abs/2403.09236) IJCV'25）
- **核心痛点**：既有外层扩散热身与收敛循环，又有内层超图构建与图卷积更新，塞进一块会超 60 行；且审稿人必问“每步建超图岂不慢死？”。
- **源码解法（`3-method.tex`）**：
  1. 拆为父子两块：`Algorithm 1 (Mainflow)` 管宏观训练调度并内嵌 `\Fn{\FMain{...}}` 子例程；`Algorithm 2 (HGRefiner)` 专管局部超图更新并在 `\Input` 标清张量维度 $\theta_j \in \mathbb{R}^{M\times C_g}$。
  2. **诚实暴露省算力分支**：在 `Algorithm 2` 显式写出 `\If{$j == N_1$}{ Construct-Hypergraph(...) } \Else{ \mathcal{G}_j \gets \mathcal{G}_{j-1} }`（每 50 步才建一次图，其余步零成本复用！）。
  3. **行号锚定重型公式**：正文直接写 `"The Patch-3DGS-HGNN referred to Line 12 of Algorithm 2 is formulated as Eq. (4)"`，伪代码管骨架、正文管矩阵细节。

### 范式 3：“图—式—码”三元色彩锚定着色器短码 & 闭式无循环几何核（代表：[TransparentGS](https://arxiv.org/abs/2504.18768) TOG'25、[StopThePop](https://arxiv.org/abs/2402.00525) TOG'24）
- **源码解法 A（三元锚定）**：`TransparentGS` 用 `tcolorbox` 写 18 行类着色器伪代码，注释同时链接正文公式与 `Fig. 5` 原理图中的**具体颜色线条**——`# \autoref{eq:depth_query} and the green lines in \autoref{fig:probes_query}`、`# \autoref{eq:tri_lerp} and the gray dashed lines in \autoref{fig:probes_query}`，读者对照图片绿线与灰虚线秒懂每一行几何意义！
- **源码解法 B（闭式边界极值）**：`StopThePop` 求 2D 高斯在瓦片 AABB 内的峰值点，不写迭代循环，只取最近角点沿两条正交边做闭式投影截断 $\min(1, \max(0, \dots))$，并在下方点破正交边零分量可省去 CUDA 核一半乘加指令。

### 范式 4：多阶段 `\Statex` 章节标题 + 右对齐 `\triangleright Eq. (X)` 公式指针（代表：[Physics-Fluid 3DGS](https://arxiv.org/abs/2503.00868) TVCG'26、[CoherentGS](https://arxiv.org/abs/2512.10369) TCSVT'26）
- **源码解法**：面向四阶段复杂系统，用不占行号的 `\Statex \textbf{Stage k: ...} \hfill(Sec.~\ref{...})` 作阶段横幅分隔，每一步核心算子行尾用 `\hfill $\triangleright$ Eq.~\eqref{...}` 指向具体方程号；对未满热身步的分支显式写出 `\ELSE \STATE \mathcal{L}_{\text{geo}} \gets 0` 保证逻辑严密闭合。

### 范式 5：显式数域维度头 + 互斥集合保证单跳树深（代表：[CRP-GS](https://arxiv.org/abs/2609.23005) IEEE TIP'26）
- **源码解法**：`\textbf{Input:}` 逐项写明 $\mathbf{F}\in\mathbb{R}^{N\times K}, \mathbf{C}\in\mathbb{Z}^{N\times M}, \mathbf{\mathcal{M}}\in\{0,1\}^N$；外层按相似度阈值从 $1$ 阶梯衰减至 $\tau_{\min}$，内层显式维护已选根节点集合 $\mathcal{R}$（检查 `i \notin \mathcal{R}` 且 `j \notin \mathcal{R}`），用 25 行代码无歧义锁死“单跳无环根叶树”性质。

### 范式 6：多周期显存换页状态机 & 深度学习先验“失效熔断门”（代表：[VINGS-Mono](https://arxiv.org/abs/2501.08286) IEEE T-RO'25、[Gaussian-LIC2](https://arxiv.org/abs/2507.04004) IJRR'26）
- **源码解法 A（零隐藏魔法数 + CPU/GPU 分级存储）**：`VINGS-Mono` 在伪代码第 1–2 行直接亮出经验常数 `\textbf{Input:} \Delta n_{\text{status}}=400, \Delta n_{\text{storage}}=200, \Delta K=8` 与具体阈值，内层管 `stable <-> unstable` 翻转（保护暂时遮挡的历史稳定高斯不被误剪），外层每 8 个关键帧按关联位姿距离 $O(K)$ 执行 GPU<->CPU 换页。
- **源码解法 B（先验熔断守卫 Safety Gate）**：`Gaussian-LIC2` 在将深度补全网络 `SPNet` 点云反投影进 SLAM 地图前，先在有效 LiDAR 掩码 $\mathbf{M}$ 上计算残差 $\delta \gets \texttt{Mean}(|(\mathbf{D}_c - \mathbf{D}_s)[\mathbf{M}]|)$，**外包一层硬守卫 `\If{$\delta < \epsilon_1$}`** 且仅在空白 $30\times 30$ 网格取深度小于 $\epsilon_2$ 的最近单点——彻底打消审稿人“神经网络域外幻觉污染激光地图”的顾虑！

---

## 3. 三套可直接复制编译的顶刊 LaTeX 伪代码模板

### 模板 A：IEEE Transactions (`IEEEtran`) 多阶段训练 + 右对齐公式锚点 + 底部复杂度脚注（最通用首选）
```latex
% 导言区: \usepackage{algorithm, algorithmic, xcolor}
\begin{algorithm}[!t]
\caption{Training \& Dynamic Structure Schedule of [MethodName]}
\label{alg:main_schedule}
\small
\begin{algorithmic}[1]
\STATE \textbf{Input:} Multi-view frames $\{\mathcal{I}_{t,v}\}_{t=1,v=1}^{T,V}$, camera parameters $\{\mathbf{K}_v, \mathbf{T}_{t,v}\}$.
\STATE \textbf{Hyperparameters:} Total steps $N_{\text{total}}$, warm-up $N_{\text{warm}}$, renewal interval $\Delta N$, thresholds $(\epsilon_1, \tau_{\min})$.
\STATE \textbf{Output:} Optimized representation $\mathcal{G}^* = \{\boldsymbol{\mu}_i, \mathbf{q}_i, \mathbf{s}_i, \alpha_i, \mathbf{f}_i\}_{i=1}^{N^*}$ and module $\Phi^*$.
\STATE \textbf{Initialize:} Construct initial $\mathcal{G}^{(0)}$; set cache/structure $\mathcal{P} \leftarrow \emptyset$.
\FOR{$\text{iter} = 1$ \textbf{to} $N_{\text{total}}$}
    \STATE \textcolor{gray}{\textit{// Stage 1: Periodic Structural Renewal with Safety Gate (Sec.~III-B)}}
    \IF{$\text{iter} \ge N_{\text{warm}}$ \textbf{and} $\text{iter} \bmod \Delta N == 0$}
        \STATE Evaluate prior residual $\delta$ on valid observations $\mathbf{M}$ \hfill $\triangleright$ Eq.~(4)
        \IF{$\delta < \epsilon_1$}
            \STATE $\mathcal{P} \leftarrow \textsc{RenewTopology}(\mathcal{G}^{(\text{iter}-1)}, \tau_{\min})$ \hfill $\triangleright$ Eq.~(6)
        \ENDIF
    \ENDIF
    \STATE \textcolor{gray}{\textit{// Stage 2: Differentiable Splatting \& Joint Optimization (Sec.~III-C)}}
    \STATE Sample $(t, v)$; query active deformations/attributes via $(\Phi, \mathcal{P})$ \hfill $\triangleright$ Eq.~(8)
    \STATE $\hat{\mathcal{I}}_{t,v}, \hat{\mathbf{D}}_{t,v} \leftarrow \textsc{Rasterize}(\mathcal{G}^{(\text{iter}-1)}, \mathbf{K}_v, \mathbf{T}_{t,v})$ \hfill $\triangleright$ Eq.~(2)
    \IF{$\text{iter} < N_{\text{warm}}$}
        \STATE $\mathcal{L} \leftarrow \mathcal{L}_{\text{photo}}(\hat{\mathcal{I}}_{t,v}, \mathcal{I}_{t,v})$ \hfill $\triangleright$ Warm-up phase
    \ELSE
        \STATE $\mathcal{L} \leftarrow \mathcal{L}_{\text{photo}} + \lambda_{\text{reg}}\mathcal{L}_{\text{reg}}(\hat{\mathbf{D}}_{t,v}, \mathcal{P})$ \hfill $\triangleright$ Eq.~(11)
    \ENDIF
    \STATE Update $(\mathcal{G}, \Phi)$ via Sparse Adam; run density control if $\text{iter} \le N_{\text{densify}}$.
\ENDFOR
\RETURN $\mathcal{G}^*, \Phi^*$
\end{algorithmic}
\vspace{2pt}\hrule\vspace{2pt}
{\footnotesize \textbf{Complexity:} Stage 2 runs in $\mathcal{O}(N \log N + |\mathcal{T}|)$ per step; Stage 1 executes $\lfloor(N_{\text{total}}-N_{\text{warm}})/\Delta N\rfloor$ times with amortized $\mathcal{O}(N K / \Delta N)$ overhead.}
\end{algorithm}
```

### 模板 B：Springer IJCV (`sn-jnl`) / `IEEEtran compsoc` 带作用域竖线与蓝色无衬线注释的 `algorithm2e` 模板
```latex
% 导言区: \usepackage[ruled,vlined,linesnumbered]{algorithm2e} \usepackage{xcolor}
\begin{algorithm}[!t]
\DontPrintSemicolon
\newcommand\mycommfont[1]{\footnotesize\sffamily\textcolor{blue}{#1}}
\SetCommentSty{mycommfont}
\SetKwInOut{Input}{Input}\SetKwInOut{Output}{Output}
\Input{Anchor features $\mathbf{F} \in \mathbb{R}^{N \times D}$, active mask $\mathcal{M} \in \{0,1\}^N$, step index $j$, period $N_1$}
\Output{Updated parameters $\widetilde{\boldsymbol{\theta}}_j \in \mathbb{R}^{N \times C_g}$}
\tcp{Lazy topology caching to avoid per-step graph construction}
\If{$j \bmod N_1 == 0$}{
    $\mathcal{G}_j \leftarrow \texttt{BuildStructure}(\mathbf{F}, \mathcal{M})$ \tcp*[r]{Eq.~(5)}
}
\Else{
    $\mathcal{G}_j \leftarrow \mathcal{G}_{j-1}$ \tcp*[r]{Reuse cached graph}
}
$\Delta\boldsymbol{\theta}_j \leftarrow \texttt{Propagate}(\mathbf{F}, \mathcal{G}_j)$ \tcp*[r]{Sec.~3.3, Eq.~(7)}
$\widetilde{\boldsymbol{\theta}}_j \leftarrow \boldsymbol{\theta}_j + \Delta\boldsymbol{\theta}_j$\;
\Return{$\widetilde{\boldsymbol{\theta}}_j$}
\caption{Structure-Guided Parameter Refinement}
\label{alg:refiner}
\end{algorithm}
```

### 模板 C：ACM TOG (`acmart`) 图—式—码三元联动着色器短码模板
```latex
% 适合迭代光线查询、瓦片队列筛选或层次树割核（15-22 行）
% 在注释中同时锚定 \autoref{eq:...} 与对应 Flatland 原理图中的彩色几何元素！
\begin{algorithm}[!t]
\caption{Iterative Depth-Guided Ray Query (\texttt{IterQuery})}
\label{alg:iter_query}
\small
\begin{algorithmic}[1]
\Require Probe buffers $\{\mathbf{p}_i, \mathcal{D}_i, \mathcal{C}_i\}$, query ray $\mathbf{o} + t\mathbf{d}$, max steps $M$, tolerance $\epsilon$
\Ensure Interpolated radiance $\mathbf{c}$
\State $\Delta d \gets \langle \mathbf{o} - \mathbf{p}_i, \mathbf{d} \rangle$, $\;\mathbf{d}_i \gets \mathbf{d}$ \Comment{Init direction, Eq.~\eqref{eq:init}}
\For{$m = 1$ \textbf{to} $M$}
    \State $z_i \gets \textsc{SampleDepth}(\mathcal{D}_i, \mathbf{d}_i)$ \Comment{Eq.~\eqref{eq:depth}, \textcolor{teal}{green segments} in Fig.~3}
    \State $\hat{t} \gets \textsc{TriLerp}(z_i \langle \mathbf{d}, \mathbf{d}_i \rangle + \Delta d, \mathbf{o}, \mathbf{p}_i)$ \Comment{Eq.~\eqref{eq:lerp}, \textcolor{gray}{dashed wavefront} in Fig.~3}
    \State $\mathbf{d}_i \gets \textsc{Normalize}(\mathbf{o} + \hat{t}\mathbf{d} - \mathbf{p}_i)$ \Comment{Update probe ray, Eq.~\eqref{eq:update}}
    \If{$|z_i - \textsc{SampleDepth}(\mathcal{D}_i, \mathbf{d}_i)| \le \epsilon$} \textbf{break} \EndIf
\EndFor
\State \Return $\textsc{TriLerp}(\textsc{SampleColor}(\mathcal{C}_i, \mathbf{d}_i), \mathbf{o}, \mathbf{p}_i)$
\end{algorithmic}
\end{algorithm}
```

---

## 4. 伪代码完稿 8 项防翻车核查清单

- [ ] **【真实顶刊事故警钟】逐字符核对触发条件下标与正文一致**：在 IEEE T-RO'25 [VINGS-Mono](https://arxiv.org/abs/2501.08286) 的 `Algorithm 1` 中，正文写每 $\Delta n_{\text{status}}=400$ 步更新状态、每 $\Delta n_{\text{storage}}=200$ 步剪枝，但伪代码第 7 行误敲成了 `\IF{j \mod \Delta n_{storage} = 0}`（与第 16 行完全重复）！完稿前必须拿手指逐行比对伪代码每个 `if` 条件与正文公式/段落的下标名称！
- [ ] **浮动定位锁死 `[!t]` 且不超单栏宽度**：双栏期刊严禁伪代码把段落拦腰截断，字号用 `\small` 或 `\footnotesize`，过长公式用 `\!` 缩紧间距防止右边界溢出。
- [ ] **符号类型四级严格区分**：花体表集合/缓冲区（$\mathcal{G}, \mathcal{B}$）、粗体大写表矩阵/变换（$\mathbf{T}, \mathbf{K}$）、粗体小写表向量（$\boldsymbol{\mu}, \mathbf{d}$）、`\textsc{SmallCaps}` 或 `\texttt{Monospace}` 表子函数名。
- [ ] **输入输出显式标注张量维度与数域**（如 $\mathbf{F}\in\mathbb{R}^{N\times K}, \mathcal{M}\in\{0,1\}^N$），消灭形状猜测。
- [ ] **不塞 5 项以上冗长损失展开式**：总损失行只写紧凑符号和并右对齐指向 `\triangleright Eq. (12)`。
- [ ] **`if / else` 初始边界闭合**：当热身期某缓冲区为空（$\mathcal{B}_{\text{gen}}=\emptyset$）时，显式写出 `\ELSE \mathcal{L}_{\text{aux}} \gets 0`。
- [ ] **正文有明确文字交叉引用**：正文中不仅写 `as shown in Algorithm 1`，最好对核心步骤精确引用到行号（`Lines 7--11 of Algorithm 1`）。
- [ ] **附一行渐近复杂度或执行频次说明**：点明重算子在整个训练周期仅触发 $K$ 次，单步摊销开销可忽略。
