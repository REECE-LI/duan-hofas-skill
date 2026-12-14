# Duan HOFAS notation and writing quick guide

## Purpose

Use this file together with [duan-writing-corpus.md](duan-writing-corpus.md) by default to check, draft, or polish an existing Markdown/manuscript or to create a Duan-style paper skeleton. It distills recurring notation, authentic phrasing, and structural organization; for an exact mathematical claim, search the monograph or open the relevant original paper.

Default review order:

1. identify the model family;
2. check Duan-first concepts, **highest priority of Duan's canonical paper symbols** (renaming external conflicting symbols rather than Duan's symbols), upright transpose `^{\mathrm{T}}`, parametric-design parameter symbols ($A_{0\sim n-1}$ for $r>1$, lowercase $a_{0\sim n-1}$ for $r=1$), dimensions, and absence of index collisions;
3. check the boundary between the unnumbered `Notations:` paragraph and model-specific definitions;
4. check that each paper-local shorthand follows the mathematical object on which it depends, and that controllers are constructed before closed-loop equations;
5. check terminology (`the ith subsystem` in switched systems, $|\varphi_i|$ instead of invented `"score"`, `"state-space form"` instead of `"first-order form"`);
6. check definitions, assumptions, and problems (separating Duan `[E]` from paper-added `[D]`);
7. check that every Theorem, Lemma, Proposition, and Corollary states its purpose inside its own statement, and check the six-part theorem structure;
8. check Duan proof templates (substitution-first, trajectory-feasibility ROEA, `Duan & Zhou 2022` Lemma 4.4 contradiction, `Part III` / `Volume I` high-order backstepping);
9. check Introduction ~1.5-page scale, three-line tables, Remark boundaries, Example/simulation narration (`"… are shown in Fig. X"`, `"It can be observed that …"`), short figure captions, `matlab/p1ot.m` plot rules, and orphan-word/Overfull layout safety.

## 1. Symbol quick reference

### 1.1 Core stacked notation

| Purpose | Preferred form | Meaning |
|---|---|---|
| derivatives from order $i$ to $j$ | $x^{(i\sim j)}$ | $[(x^{(i)})^{\mathrm{T}}\ (x^{(i+1)})^{\mathrm{T}}\ \cdots\ (x^{(j)})^{\mathrm{T}}]^{\mathrm{T}}$ |
| consecutive variables | $x_{i\sim j}$ | $[x_i^{\mathrm{T}}\ x_{i+1}^{\mathrm{T}}\ \cdots\ x_j^{\mathrm{T}}]^{\mathrm{T}}$ |
| indexed family stack | $\left.x_k^{(0\sim\mu_k-1)}\right\rvert_{k=1\sim\eta}$ | stacks heterogeneous-order state blocks |
| parameter row ($r>1$ / $r=1$) | $A_{0\sim n-1}$ / $a_{0\sim n-1}$ | $[A_0\ A_1\ \cdots\ A_{n-1}]\in\mathbb R^{r\times nr}$ (or scalar $[a_0\ a_1\ \cdots\ a_{n-1}]\in\mathbb R^{1\times n}$ when $r=1$) |
| companion matrix | $\Phi(A_{0\sim n-1})$ / $\Phi(a_{0\sim n-1})$ | state-space realization of a high-order linear equation |
| input injection | $B_c$ | normally $[0\ \cdots\ 0\ I_r]^{\mathrm{T}}$ |

Define the general convention $x^{(i\sim j)}$ in `Notations` before relying on it. This does not mean that a model-specific shorthand such as $X$ should also be defined there: introduce $X$ in the body after the relevant model has supplied its meaning, normally near first use. Do not alternate between an expanded stack and a newly invented state symbol without a reason.

### 1.2 Matrix notation

| Symbol | Use |
|---|---|
| $I_n$, $0_n$, $0_{m\times n}$ | identity, zero vector, zero matrix |
| $A^{-1}$, $A^{\mathrm{T}}$, $A^{\mathrm{H}}$ | inverse, upright transpose (`^{\mathrm{T}}`, never `\top` or italic `^T`), conjugate transpose |
| $\det A$, $\operatorname{rank}A$, $\operatorname{cond}A$ | determinant, rank, condition number |
| $\lambda_i(A)$, $\lambda_{\min}(A)$, $\lambda_{\max}(A)$ | eigenvalue notation; min/max require the source's matrix conditions |
| $\sigma_i(A)$, $\sigma_{\min}(A)$, $\sigma_{\max}(A)$ | singular values |
| $\lVert A\rVert_2$, $\lVert A\rVert_F$ | spectral and Frobenius norms |

The 2026 monograph's front-matter notation list is the first authority for these meanings. A branch paper may introduce decorated or indexed variants.

## 2. Choose symbols by model class

| Model class | Standard skeleton | Main design symbols | Do not mix with |
|---|---|---|---|
| single-order affine global FAS | $x^{(n)}=f(x^{(0\sim n-1)},t)+B(x^{(0\sim n-1)},t)u$ | $A_{0\sim n-1}$, $\Phi(A_{0\sim n-1})$, $B_c$ | multi-order $A_{k,0\sim\mu_k-1}$ |
| single-order nonaffine global FAS | $x^{(n)}=f(x^{(0\sim n-1)},t)+g(x^{(0\sim n-1)},u,t)$ | inverse input mapping $g^{-1}$ | affine $B^{-1}$ unless affine specialization is stated |
| multi-order FAS | $\left.x_k^{(\mu_k)}\right\rvert_{k=1\sim\eta}=f(\cdot)+B(\cdot)u$ | $r_k$, $\mu_k$, $\eta$, $\kappa_0$ | single-order dimension $nr$ |
| decoupled multi-order design | one parameter row $A_{k,0\sim\mu_k-1}$ for each $k$ | $\Phi(A_{k,0\sim\mu_k-1})$, $B_{ck}$ | coupled matrix $A_E$ |
| coupled multi-order design | one overall stacked closed loop | $A_E$ | a claim of $\eta$ independent closed loops |
| uncertain FAS | add $\Delta f$, $H^{\mathrm{T}}\theta$, disturbance, or perturbed input map exactly as the source does | $\rho$, $P$, $P_L$, adaptive/robust terms | symbols from another uncertainty model |
| SUB-FAS | same local model, but inversion only on the feasible set | singular set, feasible set, substability, RoEA | global-FAS conclusions without trajectory feasibility |
| strict-feedback conversion | retain the original cascade variables until the conversion is proved | transformation and recovered variables | declaring a HOFAS without the elimination chain |

Source notation wins over this table (**Duan's canonical paper symbols hold highest priority**: whenever an external or newly added symbol—switching, observer, Lyapunov/barrier function, disturbance, or external-literature symbol—collides with a Duan core/branch symbol, keep Duan's symbol unchanged and rename/decorate the external symbol). The table selects a family; it does not authorize reconstructing a formula from memory.

## 3. Definition and assumption templates

### Definition

Recommended logical order:

```text
Define the system or mapping → give all dimensions and domains → state the decisive rank/invertibility/mapping property → name the system class.
```

LaTeX skeleton:

```latex
\begin{definition}
Consider system~\eqref{eq:model}, where ... . If ... holds for all ... ,
then system~\eqref{eq:model} is called a ... FAS.
\end{definition}
```

### Assumption

State one mathematical role per assumption when possible:

```latex
\begin{assumption}\label{ass:full-actuation}
The matrix $B(X,t)$ satisfies ... for all $X\in\mathcal D$ and $t\ge 0$.
\end{assumption}
```

Do not write “all functions are sufficiently smooth” unless the required derivative order is clear from the derivation.

## 4. Six-part theorem template

The user's Zotero note “Duan规范”, based on Duan's Part III, Theorem 3.5, identifies this recurring order:

$$
\boxed{
\text{system}
\to
\text{assumptions}
\to
\text{given parameters and conditions}
\to
\text{control law}
\to
\text{auxiliary definitions}
\to
\text{performance}
}
$$

Use:

```latex
\begin{theorem}\label{thm:main}
Suppose that system~\eqref{eq:model} satisfies Assumptions~...
Let ... be arbitrarily given, and let ... satisfy ... .
Then, the following control law
\begin{equation}
  u=\cdots
\end{equation}
where ... , guarantees that ... .
\end{theorem}
```

The conclusion must name the controlled quantity, convergence type, domain of initial conditions, and exact set or performance bound. Across all 190 Theorems in the 36-paper + *Volume I* corpus, **`Let ...` openings (`63.7%`, e.g., `"Let Assumptions A1–A2 be met, and A_{0\sim n-1} be a matrix making \Phi(A_{0\sim n-1}) Hurwitz. Then..."`—using lowercase $a_{0\sim n-1}$ when $r=1$, and $F_{0\sim n-1}$ only in OD-FAS papers where open-loop $A_i(\cdot)$ already occupies $A$) and referencing a pre-constructed numbered controller (`is given by (30)`) are just as canonical as `Suppose that...` (`12.1%`) and inline controller displays**; see [theorem-writing-template.md](theorem-writing-template.md) (`T1–T6`, `L1–L6`, `P1–P5`, `C1–C4`) and [corpus-conflict-resolution.md](corpus-conflict-resolution.md). **Every Theorem, Lemma, Proposition, and Corollary must state its purpose explicitly inside its own statement** (never relegate the real goal—such as strict ROEA enlargement or Zeno exclusion—to a surrounding sentence or Remark).

## 5. Proof organization

Duan's recurring constructive proof order is:

$$
\text{control substitution}
\to
\text{closed-loop high-order equation}
\to
\text{state-space form if needed}
\to
\text{matrix/Lyapunov condition}
\to
\text{inequality or eigenstructure argument}
\to
\text{performance conclusion}.
$$

Open proofs directly with the deduction or object definition (do not start single-conclusion proofs with `"We first show that..."`). Useful verified paragraph openings and templates (full verbatim templates in [duan-writing-corpus.md](duan-writing-corpus.md)):

```text
Substituting control law (...) into system (...) gives ...
The closed-loop system (...) is equivalent to the following state-space form: ...
In view of (...), we have ...
It follows from (...) and Assumption ... that ...
Combining (...) and (...), we obtain ...
The first conclusion is then proven. / It remains to show that ...
The proof is finished. / This completes the proof. / The proof is completed.
```

- **Proof by contradiction (`Duan & Zhou 2022` Lemma 4.4 `[E]`)**: `"Suppose that [negation]. Then it follows from (x) that … Therefore, there exists … such that …, which means that [A]. On the other side, … implies that [not A]. This yields a contradiction. Thus [conclusion]. The proof is finished."` (Do not write `"We prove by contradiction"` or `"on the contrary"`.)
- **High-order backstepping (`Part III` §4 / `Volume I` §9.2 `[E]`)**: Pre-compute $\tilde P_i(A_i^{0\sim m_i-1})$ $\to$ `The First Step` ($\tilde P_2 z_2^{(0\sim 1)} = x_2^{(0\sim 1)} - [\alpha_1^{\mathrm{T}}\ 0]^{\mathrm{T}}$, $\alpha_1$) $\to$ `The Second / k-th Step` ($\dot\alpha_{k-1} = h_{k-1} + \Delta h_{k-1}$, $\alpha_k$ with $+v_{k-1}$) $\to$ `The n-th Step` ($u$) $\to$ `The Conclusion` ($V=\sum V_i$ telescoping to $\dot V\le -\mu V+n\varepsilon$, ending with `"The above process clearly proves the following result."` before `Theorem`).
- For a SUB-FAS, always prove full-time trajectory feasibility ($X(t)\in\mathcal F$ for all $t\ge 0$) in addition to closed-loop linear stability.

## 6. Verified high-frequency language

Counts below come from the main text and appendices of the 2026 Volume I extraction (supplemented by the 22-paper verbatim corpus in [duan-writing-corpus.md](duan-writing-corpus.md)). **Actively prefer Duan's authentic expressions** when drafting or polishing, while writing out nontrivial algebraic steps explicitly and avoiding AI-flavored defensive `"not X, but Y"` disclaimers:

| Phrase | Count | Function |
|---|---:|---|
| `Substituting` | 70 | begin direct algebraic substitution |
| `Therefore` | 74 | state a derived consequence |
| `It follows from` | 65 | cite the basis of a step at sentence start |
| `In view of` | 41 | combine prior equations or assumptions (`In view of`, never `In the view of`) |
| `The above result / theorem` | 58 (papers) | interpret what a proved result reveals or converts |
| `Let us consider` / `Consider` | 33+ | introduce a model, subsystem, or example |
| `Suppose that` | 20+ | introduce theorem hypotheses or contradiction negation |
| `guarantees that` | 14 | introduce the performance conclusion |
| `clearly has the following expression:` | verified `[E]` | introduce an explicit feasible/ROEA set expression |
| `construct the following controller:` | verified `[E]` | introduce controller on the feasible set before closed loop |
| `Remark` | 84 occurrences | interpretation, comparison, DOFs, or special case (never hide proof-bearing main claims here) |
| `Example` | 71 occurrences | model, procedure, or numerical illustration |

## 7. Remark and Example patterns

### Remark

Use a Remark for one of these jobs:

1. interpret why a theorem matters;
2. give a special case or limiting case;
3. identify remaining design freedom;
4. distinguish coupled and decoupled designs;
5. state realizability or feasibility restrictions;
6. compare with state-space, feedback-linearization, or backstepping approaches.

Do not hide an assumption required for correctness inside a Remark.

### Example

Preferred sequence:

$$
\text{physical/original equations}
\to
\text{variable elimination or transformation}
\to
\text{FAS model}
\to
\text{controller}
\to
\text{closed-loop equation}
\to
\text{parameter selection}
\to
\text{plots and interpretation}.
$$

If an example is continued across sections, keep the same numbering and explicitly state which earlier equations are reused.

## 8. Simulation, figure captions, and `matlab/p1ot.m` template

Report in this order:

1. model parameters and their exact provenance (separating cited plant parameters `[E]` from paper-assumed terms `[D]`);
2. initial value $X_0$ and reference/disturbance signals;
3. controller parameters $A_{0\sim n-1}$, resulting Hurwitz $\Phi(A_{0\sim n-1})$, controller expression, and assigned closed-loop equation;
4. numerical integration method, step size, tolerances, and event-handling rule;
5. figure references using Duan's sentence pattern: `"The simulation results are shown in Fig. X. It can be observed that …"` / `"… are illustrated in Fig. X."` (never `"To illustrate …, Fig. X presents …"`);
6. short figure captions (2–6 word noun phrases, e.g., `"State variables."`, `"Closed-loop response and switching signal."`, `"Singular sets and the state trajectory."`, without repeating proved theorems or multi-sentence explanations);
7. MATLAB plotting rules per user's `matlab/p1ot.m`: solid `'b-'`/`'r-'`/`'m-'` with `'linewidth', 1`, LaTeX legend `'FontSize', 12`, dashed reference lines `[0.15, 0.15, 0.15]` at `'LineWidth', 1.5`, no grid, no figure title, `axis square`, explicit `xlim`/`ylim`, `'Time(s)'` x-label, Duan variable-symbol y-labels (`'$x$ and $\dot x$'`, never `'States'`), and red vertical dashed lines `'r--'` with x-tick timestamps at switching instants;
8. accurate scope of numerical evidence—never call a finite-horizon simulation or sampled plot a proof or exact ROEA.

Never change a source parameter merely to reproduce a desired curve without first documenting the necessity and effect.

## 9. Duan style alignment vs. AI-prose pitfalls

| Pitfall to avoid | Duan-aligned practice |
|---|---|
| stripping out Duan's natural phrases (`clearly has the following expression`, `construct the following controller`) | retain and use Duan's authentic expressions from [duan-writing-corpus.md](duan-writing-corpus.md) |
| defensive `"not X, but Y"` disclaimers scattered across sections | state definitions and scope conditions positively once |
| hiding a proposition/corollary's true goal in a Remark | state the exact goal inside the Proposition/Corollary/Lemma/Theorem itself |
| single-claim proof opening `"We first show that..."` | start directly with `"Let ... By (...), ..."` or `"It follows from (...) that..."` |
| long multi-sentence figure captions + `"To illustrate ..., Fig. X presents..."` | 2–6 word noun-phrase caption + `"… are shown in Fig. X. It can be observed that …"` |
| skipping a nontrivial squeeze/continuity step behind `"Clearly"` | keep Duan's connector rhythm while writing out the explicit mathematical inequality |

### 9.1 工程控制论文写作规范

以下是本 fork 的写作要求。比例、数量和行文偏好均由作者指定。引用 Duan 时只归属可核实的原文内容。

#### 术语选择与来源

依次检查以下三级。只在讨论切换系统时使用切换信号、驻留时间等专项规范。

1. **Duan 原文 [E]**。概念和适用条件一致时，沿用原文的术语与记号，如全驱系统方法、高阶全驱系统模型、亚全驱系统、奇异集、可行集、指数吸引域、参数化设计、初始值 $X_0$、导数向量 $x^{(0\sim n-1)}$ 和增益矩阵 $A_{0\sim n-1}$。按所引文献选择 ROEA 或 RoEA，全文保持一致。
2. **已有工程文献 [E]**。Duan 未涉及的概念，查相应领域的经典文献、同类系统论文及目标期刊。核对物理含义和定义。审查时注明具体来源，区分 Duan 原文与其他文献。下表列出候选词，不能代替出处核查。
3. **本文新增概念 [D]**。只有前两级均无合适术语且确有必要时，才基于已有概念命名，给出定义，并说明数学用途、物理意义或控制设计价值。组合已有方法不自动构成新概念。禁止自造中文专业术语。译名未核实时保留英文或用平实短语描述，不确定之处标 [U]。

| 适用领域 | 常用术语举例 |
|---|---|
| 刚体动力学 | 刚体、质心、惯性张量、角动量、角速度、陀螺力矩 |
| 机器人学 | 惯性坐标系、机体坐标系、旋转矩阵、姿态误差、雅可比矩阵 |
| 欠驱系统 | 欠驱系统、内部动力学、零动态、非最小相位系统 |
| 非线性控制 | 反馈线性化、虚拟输入、相对阶、局部指数稳定性 |
| 鲁棒控制 | 模型不确定性、参数摄动、外部扰动、扰动抑制 |
| 观测器 | 状态观测器、扩张状态观测器、扰动估计、估计误差 |
| 机电系统 | 电机转矩、反作用力矩、库仑摩擦、黏性摩擦、执行器饱和 |
| 数字控制 | 采样周期、零阶保持、计算延迟、积分饱和、抗积分饱和 |
| 实验验证 | 调节时间、超调量、稳态误差、均方根误差、峰值转矩 |
| 学习控制 | 策略网络、残差学习、域随机化、模型误差、仿真到实物迁移 |

**全文计数。** 对标题、摘要、正文、图表及附录中的专业概念去重，记录概念、别名、出处或定义和分类。中英文同义词、缩写和重复出现的术语合并为一项。普通词、公式中的单个符号、文献题名以及仅为证明添加的假设不单独计数。已有概念的新译名或新符号不构成新概念。

- 若共有 $N>0$ 个不同专业概念，已核实的两级已有概念共 $E$ 个，新增概念 $D$ 个，要求 $E/N\ge 95\%$、$D/N\le 5\%$ 且 $D\le 3$。允许零新增，不为满足比例而填充术语。例如 19 个概念中新增 1 个超限，20 个中新增 1 个且其余均已核实则达标。
- 概念来源未核实的项目单列 [U]，不得计入 [E]。仅译名存疑时单独标注译名，不重复计算概念。抽查、全文缺失、来源未决或分母为零时，说明覆盖范围与未决项，不宣称全文达标。审查标记默认留在审查记录中，不写入投稿正文。

#### 用物理量、操作和条件表达含义

禁止把可以直接陈述的现象、条件、集合或误差界压缩成自造复合名词。保留有明确定义的领域通用复合术语。下表按实际含义选用，替换前核对公式和证据。

| 避免的自造表达 | 推荐写法 |
|---|---|
| 轮速消散闭环机制 | 通过轮速反馈使动量轮逐渐停止转动 |
| 姿态—动量协同收敛通道 | 同时调节机体姿态和动量轮转速 |
| 不确定性残差吸收机制 | 补偿模型不确定性引起的误差 |
| 动量泄放能力 | 说明动量轮的角动量如何降低 |
| 控制权限退化区域 | 若讨论秩亏，给出输入矩阵不满秩的区域 |
| 双轴解耦力矩生成链 | 由控制律计算两个电机的转矩 |
| 停轮可行性保障机制 | 给出轮速收敛至零的条件 |
| 闭环性能增强模块 | 写出新增控制项及其作用 |
| 互斥硬切换 | 写明何时切换及每个时刻哪个控制器工作 |
| 摄动管道 | 给出状态偏差的范围 |
| 显式收缩管道界 | 写出随时间减小的误差上界 |
| 无峰值初始化红利 | 给出初始条件并比较响应峰值 |
| 状态重置控制器 | 说明重置哪个状态、触发条件及重置方程 |
| 初值认证盲区、不可认证的初值 | 说明现有证明尚未覆盖哪些初始状态 |
| 输出初值内估计包含链 | 用公式列出各初始输出集合之间的包含关系 |

#### 符号与工程叙述

直接使用已定义的物理量。仅出现一次且可读的中间表达式直接展开。已有 $A$ 时直接写 $A^{\mathrm{T}}$，不另设 $N=A^{\mathrm{T}}$。同一物理量全文同符号，转置统一用 $^{\mathrm{T}}$。

**刚体运动与估计量。** 对 $a,b\in\mathbb R^3$，用下标 $\times$ 表示叉乘对应的反对称矩阵 $[a]_{\times}\in\mathfrak{so}(3)$，满足 $[a]_{\times}b=a\times b$。当 $R$ 将机体系分量变换到惯性系、$\omega$ 在机体系中表示时，写作 $\dot R=R[\omega]_{\times}$。采样下标放在方括号内，如 $[\omega_k]_{\times}$。

帽符号专用于估计值，如 $\hat{\delta}_{h,k}$ 表示 $\delta_{h,k}$ 的估计。审稿时按物理含义区分两种用法。若 $\hat{\omega}$ 表示估计角速度，保留其帽符号，对应的叉乘矩阵写作 $[\hat{\omega}]_{\times}$。

例如，状态反馈可直接写为

$$
v=-A_0y-A_1\dot y-A_2\ddot y.
$$

避免仅为改名引入 $\chi_0=y$、$\chi_1=\dot y$ 和 $\chi_2=\ddot y$。删除别名前核实等式在所讨论的模型下成立。若标称模型计算的反馈值与实际导数存在偏差，明确区分二者及其求值方式。独立估计量、滤波器状态和积分状态应保留并定义。

按物理对象、动力学、控制目标、全驱模型、控制器、稳定性及验证组织内容。同层标题按相同逻辑命名，例如将状态反馈控制器与复合制动控制器并列，在正文解释残余轮速。新方法先说明动机，首次出现时给出全称和缩写。逐项说明测量量、计算过程、控制项的作用及实际执行器输入。只有研究问题需要时才展开相关理论。区分理论收敛、仿真中进入容差带和实物测量结果。

## 10. IEEE Transactions opening, Notations, and tables

### 10.1 Introduction scale

For an approximately eight-page IEEE Transactions manuscript, use about one and a half pages for the Introduction as the default editing target. This is a proportional drafting rule rather than a source theorem or an inflexible venue limit. The Introduction should normally contain the motivation, focused literature gap, contributions, organization, and the compact `Notations:` paragraph without crowding out the technical sections.

### 10.2 What belongs in `Notations`

Place an italic `Notations:` paragraph at the end of the Introduction for conventions used throughout the article, for example:

```latex
\emph{Notations:} The arguments $(t)$ of variables are omitted when no
confusion arises. For any $x\in\mathbb R^r$,
\begin{equation*}
x^{(0\sim n-1)}=
\begin{bmatrix}
x^{\mathrm{T}} & \dot x^{\mathrm{T}} & \cdots & (x^{(n-1)})^{\mathrm{T}}
\end{bmatrix}^{\mathrm{T}}.
\end{equation*}
```

Use `=` for these notation conventions. Do not use `:=`, `\operatorname{col}`, or `\col`; display the row or column stack explicitly in the form used by Duan. The same rule applies to notation-only displays for parameter rows and companion matrices.

Keep model-specific constructions out of this paragraph. In particular, a convenience state $X$, a feasible set, a singularity margin, a switching map, or an ROEA belongs in the body where its mathematical role first appears. New switching-extension symbols are legitimate paper-local notation, but they must not be presented as Duan's original notation.

### 10.3 Model before dependent notation

State the mathematical object being studied before introducing any paper-local abbreviation derived from it. For example, when a single-order affine HOFAS is the selected model family, one may write

```latex
\begin{equation}
x^{(n)}=f_i\!\left(x^{(0\sim n-1)}\right)
+B_i\!\left(x^{(0\sim n-1)}\right)u_i,
\end{equation}
For convenience, define
\begin{equation}
X=x^{(0\sim n-1)}.
\end{equation}
```

Retain time arguments when the selected Duan model family is time varying, and replace this example with the correct single-order, multi-order, affine, nonaffine, global-FAS, or SUB-FAS form. The reusable rule is only the dependency order: the model must precede a shorthand defined from that model. It does not prescribe a fixed order for feasible sets, assumptions, controllers, switching quantities, or later results; arrange those items according to the mathematical argument of the manuscript.

In Duan's 32 first-author papers, `:=` appears `0/32` times `[E]`: body definitions use `=` (`8/32` papers, e.g., `Duan 2023 TCYB`) or `\triangleq` (`24/32` papers, e.g., `Overview 2024`, `OD-FAS 2026`), whereas `:=` comes from coauthored papers such as `Yang & Duan 2026`. Prefer `=` or `\triangleq` in pure Duan style (see [corpus-conflict-resolution.md](corpus-conflict-resolution.md)).

### 10.4 Tables

Use the IEEE three-line table form by default. Load `booktabs`, use `\toprule`, `\midrule`, and `\bottomrule`, and omit vertical rules and fully boxed grids:

```latex
\begin{table}[t]
\caption{...}
\label{tab:...}
\centering
\begin{tabular}{lll}
\toprule
Item & Condition & Meaning \\
\midrule
... & ... & ... \\
\bottomrule
\end{tabular}
\end{table}
```

Use `table*` only when the content genuinely requires both columns; do not replace the three-line structure with dense cell borders.

## 11. Final drafting check

- Engineering papers follow section 9.1. Check concept counts and sources, flag unresolved terms, and replace invented labels and redundant aliases.
- Check parallel headings, method names, the measurement-to-actuator derivation and the evidence for each claim.

- Introduction is proportionate to the manuscript; for an eight-page Transactions draft, about one and a half pages is the default target;
- article-wide conventions are in the end-of-Introduction `Notations:` paragraph;
- notation displays use `=` and explicit matrix stacks, not `:=`, `\operatorname{col}`, or `\col`;
- each paper-local shorthand follows the model or object on which it depends, while the remaining definitions follow the manuscript's own logic;
- tables use `\toprule`, `\midrule`, and `\bottomrule` without vertical rules;
- model family identified;
- symbols selected from the correct branch;
- dimensions stated;
- stacks defined before use;
- theorem follows the six-part order;
- proof begins with explicit substitution;
- exact performance conclusion stated;
- global FAS and SUB-FAS conclusions not mixed;
- source formula reopened when mathematical correctness matters;
- TAC adaptation applied without changing the mathematics.
