---
title: '有界变差函数与连续函数空间的对偶'
published: 2026-12-02
description: '从分划与 Jordan 分解出发，用点求值、定积分和康托尔测度理解连续线性泛函的 Stieltjes 表示。'
category: '实分析'
tags: ['有界变差', 'Jordan 分解', 'Riesz 表示定理']
series: '测度与积分'
seriesOrder: 2
draft: false
---

沿着函数图像从左向右走，把每一次上升和下降的高度都按正数相加，得到的总路程就是**全变差**。它可以记录跳跃，也可以记录普通导数看不见的连续变化。

设函数 $f: [a, b] \to \mathbb{R}$。取闭区间 $[a, b]$ 的任意一个有限分划

$$
P: \quad a = x_0 \lt x_1 \lt x_2 \lt \dots \lt x_n = b
$$

定义 $f$ 关于分划 $P$ 的变差为相邻分点函数值之差的绝对值之和：

$$
V(f, P) = \sum_{k=1}^{n} \vert f(x_k) - f(x_{k-1})\vert
$$

对 $[a, b]$ 的**所有可能分划 $P$** 取上确界，得到 $f$ 在 $[a, b]$ 上的**全变差**（Total Variation）：

$$
V_a^b(f) = \sup_{P} \sum_{k=1}^{n} \vert f(x_k) - f(x_{k-1})\vert
$$

如果 $V_a^b(f) \lt \infty$，则称 $f$ 是 $[a, b]$ 上的**有界变差函数**，记作 $f \in \mathrm{BV}[a, b]$。

## 直观理解与几何意义

- **竖直方向累计路程**：想象一个质点沿着曲线 $y = f(x)$ 从 $x = a$ 移动到 $x = b$。全变差 $V_a^b(f)$ 衡量的不是起点与终点的高度差 $\vert f(b) - f(a)\vert$，而是质点在 $y$ 轴方向上累计上升和下降的总路程（向上走与向下走均按正路程累加）。

- **可求长曲线（Rectifiable Curves）**：平面参数曲线 $\gamma(t) = \big(x(t), y(t)\big)$（$t \in [a, b]$）具有有限弧长 $L(\gamma) \lt \infty$ 的**充分必要条件**是两个坐标分量 $x(t), y(t)$ 均属于 $\mathrm{BV}[a, b]$，且弧长满足双边估计：

  $$
  \max\big\{V_a^b(x),\, V_a^b(y)\big\} \le L(\gamma) \le V_a^b(x) + V_a^b(y)
  $$

## 核心定理与结构性质

以下性质均针对闭区间上的实值函数。

### Jordan 分解定理（核心结构定理）

函数 $f \in \mathrm{BV}[a, b]$ 的**充分必要条件**是：$f$ 可以表示为两个单调递增函数之差

$$
f(x) = f_1(x) - f_2(x), \qquad x \in [a, b]
$$

- **全变差分解**：令变差函数 $v(x) = V_a^x(f)$（规定 $v(a) = 0$），则 $v(x)$ 与 $v(x) - f(x)$ 均为单调递增函数，即 $f(x) = v(x) - \big(v(x) - f(x)\big)$。

- **正变差与负变差分解**：若分别把所有正增量 $(\Delta f)^+ = \max\{\Delta f, 0\}$ 和负增量 $(\Delta f)^- = \max\{-\Delta f, 0\}$ 分别沿分划求和，再对所有分划取上确界，所得的量记为**正变差** $P_a^x(f)$ 与**负变差** $N_a^x(f)$，则有最简分解：

  $$
  V_a^x(f) = P_a^x(f) + N_a^x(f), \qquad f(x) - f(a) = P_a^x(f) - N_a^x(f)
  $$

### 几乎处处可微且导数勒贝格可积

结合 Jordan 分解与**勒贝格单调函数可微性定理**，任何 $f \in \mathrm{BV}[a, b]$ 在 $[a, b]$ 上都**几乎处处可微**，且导函数 $f' \in L^1([a, b])$，满足不等式

$$
\int_a^b \vert f'(t)\vert \,dt \le V_a^b(f)
$$

当且仅当 $f \in \mathrm{AC}[a, b]$（绝对连续）时，上述不等式取等号。

### 间断点至多可数且均为第一类间断点

有界变差函数**不要求连续**，但由于它是两个单调函数之差，其不连续性受到严格限制：

- 每个内点的左右极限都存在，端点处相应的单侧极限也存在。
- 整个区间上的间断点集合**至多可数**。

### Lebesgue 分解定理

取内部右连续的规范化代表元，并固定各分量在左端点的初值。对相应的 Stieltjes 测度作唯一分解，得到绝对连续、纯点和奇异连续三个互相奇异的测度。对它们分别取累积函数，有

$$
f = f_{\mathrm{ac}} + f_{\mathrm{j}} + f_{\mathrm{sc}}
$$

- $f_{\mathrm{ac}}$：**绝对连续部分**，满足 $f_{\mathrm{ac}}(x) - f_{\mathrm{ac}}(a) = \int_a^x f'(t)\,dt$；
- $f_{\mathrm{j}}$：**跳跃部分**（纯点部分），由至多可数个阶跃函数的级数构成；
- $f_{\mathrm{sc}}$：**奇异连续部分**，处处连续、几乎处处导数为零（非平凡的例子是**康托尔函数**）。

## 典型正反例对比

连续性与有界变差性**互不包含**——连续函数可以因为无限高频震荡而失去有界变差性，有界变差函数也可以包含可数个跳跃间断点：

| **函数例子（定义在 [0,1] 上）** | **是否连续** | **是否属于 BV[0,1]** | **全变差与关键原因分析** |
| --- | --- | --- | --- |
| **单调有界函数**（如阶梯函数、康托尔函数） | 不一定 | **是** | $V_0^1(f) = \vert f(1) - f(0)\vert$；单调函数沿途无折返，总路程等于首尾净高度差 |
| **Lipschitz 或 $C^1$ 函数** | **是** | **是** | $V_0^1(f) = \int_0^1 \vert f'(t)\vert \,dt \lt \infty$；总变差直接由导数绝对值的积分给出 |
| $x\sin(1/x)$，令 $f(0)=0$ | 是 | 否 | 在 $x_k=2/((2k+1)\pi)$ 处函数值交替为 $\pm x_k$。相邻点的增量绝对值为 $x_k+x_{k+1}$，其级数发散。 |
| $x^2\sin(1/x)$，令 $f(0)=0$ | 是 | 是 | 导数有界，故函数是 Lipschitz 的。更一般地，若 $\alpha,\beta>0$，则 $x^\alpha\sin(1/x^\beta)$ 在 $0$ 处补零后有界变差当且仅当 $\alpha>\beta$。 |

## 连续函数上的线性泛函

连续函数空间 $C[a, b]$ 的连续对偶空间 $C[a, b]^*$ 与**规范化有界变差函数空间** $\mathrm{NBV}[a, b]$ 之间存在一个**等距同构**（Isometric Isomorphism）。这一经典对应由**里斯表示定理**（Riesz Representation Theorem）与 **Lebesgue–Stieltjes 测度**共同搭建，将抽象的线性泛函转化为具体的黎曼-斯蒂尔杰斯积分：

$$
C[a, b]^* \;\xrightarrow[\cong]{\text{Riesz 表示定理}}\; \mathcal{M}[a, b] \;\xrightarrow[\cong]{\text{Lebesgue–Stieltjes 对应}}\; \mathrm{NBV}[a, b]
$$

其中 $\mathcal{M}[a, b]$ 表示闭区间 $[a, b]$ 上全体有限正则 Borel 符号测度（在复数域上则为复测度）构成的空间。

## Riesz 表示定理

设 $C[a, b]$ 配备上确界范数 $\Vert f\Vert_\infty = \sup_{x \in [a, b]} \vert f(x)\vert$。其对偶空间 $C[a, b]^*$ 由全体有界线性泛函 $\Lambda: C[a, b] \to \mathbb{R}$ 组成，配备算子范数：

$$
\Vert \Lambda\Vert_{C[a, b]^*} = \sup_{\Vert f\Vert_\infty \le 1} \vert \Lambda(f)\vert
$$

**Riesz–Markov–Kakutani 表示定理**指出：

1. **积分表示**：对任意有界线性泛函 $\Lambda \in C[a, b]^*$，存在**唯一**的有限正则 Borel 符号测度 $\mu \in \mathcal{M}[a, b]$，使得对所有 $f \in C[a, b]$ 都有

   $$
   \Lambda(f) = \int_{[a, b]} f(x)\,d\mu(x)
   $$

2. **范数等距**：泛函的算子范数恰好等于符号测度 $\mu$ 的**全变差测度** $\vert \mu\vert$ 在整个区间上的总质量：

   $$
   \Vert \Lambda\Vert_{C[a, b]^*} = \vert \mu\vert ([a, b]) = \mu^+([a, b]) + \mu^-([a, b])
   $$

   其中 $\mu = \mu^+ - \mu^-$ 为测度的 Jordan 分解。

**等距性的证明核心**：

- **上界显然**：由三角不等式，$\left\vert \int_{[a, b]} f\,d\mu\right\vert \le \int_{[a, b]} \vert f\vert \,d\vert \mu\vert \le \Vert f\Vert_\infty \vert \mu\vert ([a, b])$，故 $\Vert \Lambda\Vert \le \vert \mu\vert ([a, b])$。
- **下界逼近（Hahn 分解 + Urysohn 引理）**：由 Hahn 分解定理，将 $[a, b]$ 划分为两个互不相交的 Borel 集 $P$（正集）与 $N$（负集），使得 $\mu \ge 0$ 在 $P$ 上成立、$\mu \le 0$ 在 $N$ 上成立。理想测试函数 $h = \mathbf{1}_P - \mathbf{1}_N$ 满足 $\int_{[a, b]} h\,d\mu = \vert \mu\vert ([a, b])$，但它未必连续。利用 Borel 测度的正则性，分别取紧子集 $K_1 \subset P$ 与 $K_2 \subset N$ 使 $\vert \mu\vert (P \setminus K_1)$ 与 $\vert \mu\vert (N \setminus K_2)$ 任意小，再由 **Urysohn 引理**构造连续函数 $f \in C[a, b]$ 满足 $\Vert f\Vert_\infty \le 1$ 且 $f\vert_{K_1} = 1$、$f\vert_{K_2} = -1$，即可使 $\vert \Lambda(f)\vert$ 任意逼近 $\vert \mu\vert ([a, b])$。

## 从测度到规范化有界变差函数

为了把抽象的符号测度 $\mu$ 还原为一元实函数 $g$，我们自然希望将 $g(x)$ 定义为 $\mu$ 的“累积分布函数”。但直接使用整个 $\mathrm{BV}[a, b]$ 会遇到**不唯一性**问题：

- 若 $g_1$ 与 $g_2$ 相差一个常数，它们诱导的测度完全相同；
- 若 $g_1$ 与 $g_2$ 仅在内部跳跃点处的取值不同（例如一个左连续、一个右连续），它们对所有连续函数积分的结果也完全相同。

### 规范化空间 $\mathrm{NBV}[a, b]$ 的定义

为消除上述冗余自由度，定义**规范化有界变差函数空间** $\mathrm{NBV}[a, b]$ 为满足以下两个附加条件的 $g \in \mathrm{BV}[a, b]$：

1. **左端点归零**：$g(a) = 0$（消除常数差）；
2. **内部右连续**：$g$ 在开区间 $(a, b)$ 上处处右连续，即对所有 $x \in (a, b)$ 均有 $\lim_{y \to x^+} g(y) = g(x)$（注意此处刻意不要求在左端点 $a$ 处右连续，以便容纳 $x = a$ 处的点质量）。

在 $\mathrm{NBV}[a, b]$ 上，全变差 $V_a^b(g)$ 直接构成一个真正的**范数**（而不再只是半范数，因为 $V_a^b(g) = 0$ 结合 $g(a) = 0$ 推出 $g \equiv 0$）。

### 双向一一对应与端点细节

- **从测度 $\mu \in \mathcal{M}[a, b]$ 到函数 $g \in \mathrm{NBV}[a, b]$**： 令 $g(a) = 0$，并对所有 $x \in (a, b]$ 定义

  $$
  g(x) = \mu([a, x])
  $$

  - 由 $\mu = \mu^+ - \mu^-$，$g(x) = \mu^+([a, x]) - \mu^-([a, x])$ 是两个单调递增函数之差，故 $g \in \mathrm{BV}[a, b]$；
  - 对任意 $x \in (a, b)$，当 $y \downarrow x$ 时，集合列 $[a, y]$ 单调递减交于 $[a, x]$，由有限测度的从上连续性得 $\lim_{y \to x^+} g(y) = \mu([a, x]) = g(x)$，验证了 $(a, b)$ 上的右连续性；
  - **点质量机制**：左端点跳跃 $g(a^+) - g(a) = \mu(\{a\})$ 精确记录了 $x = a$ 处的 Dirac 质量；内部跳跃 $g(x) - g(x^-) = \mu(\{x\})$ 记录了 $x \in (a, b]$ 处的点质量。

- **从函数 $g \in \mathrm{NBV}[a, b]$ 到测度 $\mu_g \in \mathcal{M}[a, b]$**： 利用 Jordan 分解 $g = g_1 - g_2$（取规范化单调递增函数 $g_1(a)=g_2(a)=0$ 且在 $(a, b)$ 右连续），每个 $g_i$ 唯一确定一个正 Borel 测度 $\mu_{g_i}$，其在半开区间与左端点上的赋值为：

  $$
  \mu_{g_i}(\{a\}) = g_i(a^+), \qquad \mu_{g_i}((s, t]) = g_i(t) - g_i(s) \quad (a \lt s \lt t \le b)
  $$

  令 $\mu_g = \mu_{g_1} - \mu_{g_2}$，则对任意连续函数 $f \in C[a, b]$，Lebesgue–Stieltjes 积分与经典黎曼-斯蒂尔杰斯积分完全一致：

  $$
  \Lambda(f) = \int_{[a, b]} f(x)\,d\mu_g(x) = \int_a^b f(x)\,dg(x)
  $$

### 全变差范数等距：$\vert \mu_g\vert ([a, b]) = V_a^b(g)$

将闭区间 $[a, b]$ 剖分为 $\{a\} \sqcup (a, b]$：

- 在 $(a, b]$ 上，区间全变差 $V_{a^+}^b(g) = \lim_{s \to a^+} V_s^b(g)$ 恰好等于测度全变差 $\vert \mu_g\vert ((a, b])$；
- 在左端点 $a$ 处，分划的第一个子区间 $[a, x_1]$ 当 $x_1 \to a^+$ 时贡献 $\vert g(x_1) - g(a)\vert \to \vert g(a^+)\vert = \vert \mu_g\vert (\{a\})$。

两项相加即得完整的等距恒等式：

$$
\Vert \Lambda\Vert_{C[a, b]^*} = \vert \mu_g\vert ([a, b]) = V_a^b(g)
$$

## 三大空间对照与典型泛函实例

通过上述两步同构，三个空间在代数结构、范数几何与具体算例上形成了精确的一一映射：

| **维度** | **连续函数对偶空间 C[a,b]∗** | **Borel 符号测度空间 M[a,b]** | **规范化有界变差空间 NBV[a,b]** |
| --- | --- | --- | --- |
| **空间元素** | 有界线性泛函 $\Lambda$ | 有限正则 Borel 符号测度 $\mu$ | 满足 $g(a)=0$ 且 $(a,b)$ 右连续的 $g$ |
| **作用方式** | $\Lambda(f)$ | $\displaystyle\int_{[a, b]} f(x)\,d\mu(x)$ | $\displaystyle\int_a^b f(x)\,dg(x)$（Riemann–Stieltjes 积分） |
| **Banach 范数** | 算子范数 $\Vert \Lambda\Vert = \sup_{\Vert f\Vert_\infty \le 1} \vert \Lambda(f)\vert$ | 测度全变差 $\Vert \mu\Vert = \vert \mu\vert ([a, b])$ | 函数全变差 $\Vert g\Vert_{\mathrm{NBV}} = V_a^b(g)$ |
| **点求值泛函** | $\Lambda(f) = f(x_0)$（$x_0 \in (a, b]$） | Dirac 测度 $\delta_{x_0}$ | 阶跃函数 $g(x) = \mathbf{1}_{[x_0, b]}(x)$ |
| **标准定积分** | $\Lambda(f) = \displaystyle\int_a^b f(x)\,dx$ | 一维勒贝格测度 $\mathcal{L}^1\vert_{[a, b]}$ | 线性函数 $g(x) = x - a$ |
| **权重积分** | $\Lambda(f) = \displaystyle\int_a^b f(x)w(x)\,dx$（$w \in L^1$） | 绝对连续测度 $d\mu = w\,dx$ | 绝对连续函数 $g(x) = \displaystyle\int_a^x w(t)\,dt$ |
| **奇异连续泛函** | 康托尔泛函 $\Lambda_C(f)$ | 康托尔测度 $\mu_C$ | 康托尔函数（魔鬼阶梯）$c(x)$ |

### 推论：$C[a, b]$ 的非自反性（Non-reflexivity）

这一同构直接揭示了 $C[a, b]$ 为什么**不是自反 Banach 空间**：

- $C[a, b]$ 是**可分**的（例如有理系数多项式在其中稠密）；
- 但其对偶空间 $C[a, b]^* \cong \mathrm{NBV}[a, b]$ **不可分**——对任意两个不同的点 $s \lt t \in (a, b)$，对应的阶跃函数 $g_s = \mathbf{1}_{[s, b]}$ 与 $g_t = \mathbf{1}_{[t, b]}$ 在 $\mathrm{NBV}$ 范数下的距离恒为 $V_a^b(g_s - g_t) = 2$，构成了不可数个两两距离为 $2$ 的元素。
- 若 $X=C[a,b]$ 自反，典范映射便把可分的 $X$ 等距映满 $X^{**}$。由“对偶可分蕴含原空间可分”，将该结论用于 $X^*$，可知 $X^*$ 也应可分，与上面的点求值例子矛盾。

康托尔函数的全变差为一，而导数的积分为零。下一篇从这个例子讨论何时能由导数恢复函数。[绝对连续函数与微积分基本定理](/posts/real-analysis/absolute-continuity/)
