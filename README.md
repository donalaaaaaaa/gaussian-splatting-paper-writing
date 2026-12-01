gaussian-splatting-paper-writing

3DGS / 4DGS 与神经渲染顶刊顶会（IEEE TPAMI / IJCV / ACM TOG / IEEE TVCG / TIP / TMM / TCSVT / T-RO / IJRR / RA-L 及 CVPR / ECCV / SIGGRAPH / NeurIPS / ICLR）独立完整的论文写作、伪代码工程与现代插图设计技能包。

核心特性
1. 样本底座：基于 2024-2026 年 56+ 篇代表作（含 38 篇顶刊正式发表或录用论文的 LaTeX 源码级拆解）提炼，自包含、零外部依赖。
2. 六大原型与六大顶刊集群路由：覆盖理论几何优化、压缩加速、新动态/物理表示、前馈逆渲染、自动驾驶街景/SLAM、会议转顶刊长文扩展。
3. 核心创新段五步推进闭环：
   - 第 1 拍（两层痛点立靶）：点明原生静态或前人设计失效原因，并顺手封死最直觉的笨办法
   - 第 2 拍（我们做了什么）：给出最小、最直接的结构动作并自然引出公式
   - 第 3 拍（内在机理）：紧随公式讲透信号分流方向与梯度回传路径
   - 第 4 拍（解决了什么问题）：精准扣回第 1 拍的具体病灶
   - 第 5 拍（优势效果）：落到显存、帧率或几何保真收益，并联动旁侧内嵌微消融对比小图
   - 两处克制边界：基础设定段平实直叙不造伪痛点；纯闭式几何推导段砍掉段末吹捧语
4. 现代无框开放画布插图规范：方法章禁用老式 Matplotlib 四面封死黑框与复读主表的柱状图，统一采用纯白无框开放画布、径向柔光衰减高斯核与方法章内嵌 w/o vs w/ 开关对比小图。
5. 源码级伪代码与防杠实验体系：涵盖 6 类顶刊 Algorithm 模板、12 种主表版式、同位置替代设计正面 PK 消融、Oracle 理论上界及投稿前 12 条红线终审清单。

目录结构
- SKILL.md：主入口路由表、端到端七步工作流与投稿前 12 条红线终审清单
- references/01-title-abstract-intro-related.md：11 类标题公式、Index Terms、6 套摘要骨架、引言立靶与相关工作划界
- references/02-method-and-mechanism.md：章节树编排、五步推进闭环（含两层痛点与两处克制）、字节记账与 11 类机理证明
- references/03-experiments-tables-ablations-external.md：12 种主表版式、局部劣势指标诚实归因、10 种防杠与替代设计消融
- references/04-figures-and-captions.md：Teaser 构图、方法章内嵌开关对比小图、无框开放画布 Flatland 截面图与三段式图注
- references/05-journal-extension-and-templates.md：会议转顶刊 >40%-50% 扩容策略、125+ 原文句式库与 56 篇标杆总索引
- references/06-pseudocode-and-algorithms.md：伪代码准入门控、6 类顶刊源码级 Algorithm 范式与可编译 LaTeX 模板
- references/07-autonomous-driving-and-dynamic-4dgs.md：动态 4DGS、自动驾驶街景重建与高斯 SLAM 专章
