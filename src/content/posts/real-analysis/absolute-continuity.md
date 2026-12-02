---
title: '绝对连续函数与勒贝格微积分基本定理'
published: 2026-12-02
description: '用康托尔函数说明导数为何会丢失增量，再用截断、Vitali 覆盖与 Lusin 条件证明积分还原公式。'
category: '实分析'
tags: ['绝对连续', 'Lebesgue 积分', '康托尔函数']
series: '测度与积分'
seriesOrder: 3
draft: false
---

**绝对连续函数**（Absolutely Continuous Function，记作 $\mathrm{AC}[a, b]$）是实分析与测度论中的核心概念，它精准刻画了**能使牛顿-莱布尼茨公式在勒贝格积分意义下成立**的函数类。

设函数 $f: [a, b] \to \mathbb{R}$。如果对任意 $\varepsilon \gt 0$，都存在 $\delta \gt 0$，使得对 $[a, b]$ 中任意有限个**互不相交**的开区间 $(a_1, b_1), (a_2, b_2), \dots, (a_n, b_n)$，只要它们的总长度满足

$$
\sum_{k=1}^{n} (b_k - a_k) \lt \delta
$$

就有函数增量之和满足

$$
\sum_{k=1}^{n} \vert f(b_k) - f(a_k)\vert \lt \varepsilon
$$

则称 $f$ 在 $[a, b]$ 上**绝对连续**。

与一致连续性只限制**单个**小区间上的振幅不同，绝对连续性要求在**任意多个互不相交区间**上函数变化的累积总和也能被区间总长度统一控制。

## 核心定理：勒贝格微积分基本定理

在黎曼积分中，牛顿-莱布尼茨公式要求导函数 $f'$ 黎曼可积（例如连续）；而在勒贝格积分中，绝对连续性给出了该公式成立的**充要条件**：

函数 $f \in \mathrm{AC}[a, b]$ 的充分必要条件是以下三条同时成立：

1. $f$ 在 $[a, b]$ 上**几乎处处可微**；

2. 导函数 $f'$ 在 $[a, b]$ 上**勒贝格可积**，即 $f' \in L^1([a, b])$；

3. 对任意 $x \in [a, b]$，微积分基本定理成立：

   $$
   f(x) - f(a) = \int_a^x f'(t)\,dt
   $$

从现代分析的视角看，绝对连续性具有两重等价几何与测度意义：

- **测度绝对连续性**：若 $f$ 绝对连续且单调递增，其诱导的勒贝格-斯蒂尔杰斯测度 $\mu_f$ 关于一维勒贝格测度 $\mathcal{L}^1$ 绝对连续（$\mu_f \ll \mathcal{L}^1$），导数 $f'$ 正是 Radon-Nikodym 导数 $\frac{d\mu_f}{d\mathcal{L}^1}$。
- **一维 Sobolev 空间**：$\mathrm{AC}[a, b]$ 与一维 Sobolev 空间 $W^{1,1}(a, b)$ 在几乎处处相等意义下完全重合，其弱导数即为其经典几乎处处导数。

## 经典反例：康托尔函数（魔鬼阶梯）

仅满足“连续”甚至“有界变差（几乎处处可微）”，仍不足以保证微积分基本定理成立。最经典的反例是定义在 $[0, 1]$ 上的**康托尔函数**（Cantor function，又称“魔鬼阶梯”）：

在康托尔集的补集上，函数在每个连通分支内都取常值。

- **几乎处处导数为零**：在构造康托尔集时每次挖去的开区间（如 $(1/3, 2/3)$、$(1/9, 2/9)$、$(7/9, 8/9)$ 等）上，函数图像完全水平。这些平直区间的总长度为 $1$，因此 $f'(x) = 0$ 在 $[0, 1]$ 上几乎处处成立。
- **增量集中于零测集**。第 $n$ 步剩下 $2^n$ 个闭区间，总长度为 $(2/3)^n$。函数在每个区间两端的增量都是 $2^{-n}$，所以增量之和恒等于 $1$。区间总长度趋于零，直接违反绝对连续性的定义。于是 $\int_0^1 f'(t)\,dt=0$，而 $f(1)-f(0)=1$。

## 函数正则性层级对比

在闭区间 $[a, b]$ 上，常见函数类的严格包含关系为：

$$
C^1[a, b] \subsetneq \mathrm{Lip}[a, b] \subsetneq \mathrm{AC}[a, b] \subsetneq \mathrm{BV}[a, b] \cap C[a, b] \subsetneq C[a, b]
$$

| **函数空间** | **核心限制条件** | **几乎处处可微** | **牛顿-莱布尼茨公式** | **区分相邻层级的典型例子** |
| --- | --- | --- | --- | --- |
| **连续函数** $C[a, b]$ | 单区间 $\lvert x - y \rvert \lt \delta \implies \lvert f(x) - f(y) \rvert \lt \varepsilon$ | 否 | 否 | 魏尔斯特拉斯函数（处处不可微） |
| **连续有界变差** $\mathrm{BV} \cap C$ | 任意分割总变差 $V_a^b(f) \lt \infty$ | 是，且 $f' \in L^1$ | 否（可能含奇异连续部分） | 康托尔函数（$f' = 0$ a.e. 但非常数） |
| **绝对连续函数** $\mathrm{AC}[a, b]$ | 多区间 $\sum (b_k - a_k) \lt \delta \implies \sum \lvert f(b_k) - f(a_k) \rvert \lt \varepsilon$ | 是，且 $f' \in L^1$ | **成立** | $f(x) = \sqrt{x}$ 在 $[0, 1]$ 上（导数无界） |
| **Lipschitz 函数** $\mathrm{Lip}[a, b]$ | 存在常数 $L$ 使 $\lvert f(x) - f(y) \rvert \le L\lvert x - y \rvert$ | 是，且 $f' \in L^\infty$ | **成立** | $f(x) = \lvert x \rvert$ 在 $[-1, 1]$ 上（$0$ 点不可微） |
| **连续可微函数** $C^1[a, b]$ | 处处可微且 $f'$ 连续 | 处处可微 | **成立**（黎曼意义也成立） | — |

证明分两个方向。从不定积分推出绝对连续性，用到可积函数在小测度集合上的积分估计。反方向则要说明绝对连续函数若导数几乎处处为零，就只能是常数。

## 充分性（$\Leftarrow$）：从不定积分到绝对连续性

假设存在 $g \in L^1([a, b])$ 使得 $f(x) - f(a) = \int_a^x g(t)\,dt$ 对所有 $x \in [a, b]$ 成立（根据**勒贝格微分定理**，此 $g$ 在 $[a, b]$ 上几乎处处等于 $f'$）。

取 $[a, b]$ 中任意有限个互不相交的开区间 $(a_1, b_1), \dots, (a_n, b_n)$，记它们的并集为 $E = \bigcup_{k=1}^n (a_k, b_k)$，其一维勒贝格测度为 $m(E) = \sum_{k=1}^n (b_k - a_k)$。利用三角不等式与积分的可加性：

$$
\sum_{k=1}^n \vert f(b_k) - f(a_k)\vert = \sum_{k=1}^n \left\vert \int_{a_k}^{b_k} g(t)\,dt \right\vert \le \sum_{k=1}^n \int_{a_k}^{b_k} \vert g(t)\vert \,dt = \int_E \vert g(t)\vert \,dt
$$

因此，只需证明**勒贝格积分的绝对连续性**：对任意 $\varepsilon \gt 0$，存在 $\delta \gt 0$，使得只要 $m(E) \lt \delta$，就有 $\int_E \vert g(t)\vert \,dt \lt \varepsilon$。

**截断法推导**：

1. 令截断函数 $\vert g\vert_M(t) = \min\{\vert g(t)\vert, M\}$。当 $M \to \infty$ 时，$\vert g\vert_M(t)$ 单调递增趋于 $\vert g(t)\vert$，由单调收敛定理（或控制收敛定理），对任意 $\varepsilon \gt 0$，可固定充分大的 $M \gt 0$ 使得

   $$
   \int_a^b \big(\vert g(t)\vert - \vert g\vert_M(t)\big)\,dt \lt \frac{\varepsilon}{2}
   $$

2. 选取 $\delta = \frac{\varepsilon}{2M}$。当 $m(E) \lt \delta$ 时，有

   $$
   \int_E \vert g(t)\vert \,dt = \int_E \big(\vert g(t)\vert - \vert g\vert_M(t)\big)\,dt + \int_E \vert g\vert_M(t)\,dt \lt \frac{\varepsilon}{2} + M \cdot m(E) \lt \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon
   $$

这就证明了 $f \in \mathrm{AC}[a, b]$。

## 从绝对连续性到积分还原公式

设 $f \in \mathrm{AC}[a, b]$，我们需要依次解决“可微性”、“导数可积性”以及“积分还原公式”三个问题。

### 有界变差与导数的可积性

1. **有界变差性**：在 $f \in \mathrm{AC}[a, b]$ 的定义中取 $\varepsilon = 1$，得到对应的 $\delta \gt 0$。将 $[a, b]$ 等分为 $N$ 个长度均小于 $\delta$ 的子区间 $[x_{j-1}, x_j]$。在每个子区间 $[x_{j-1}, x_j]$ 上，任意分划的振幅和都不超过 $1$，故该子区间上的全变差 $V_{x_{j-1}}^{x_j}(f) \le 1$。由全变差的可加性：

   $$
   V_a^b(f) = \sum_{j=1}^N V_{x_{j-1}}^{x_j}(f) \le N \lt \infty
   $$

   因此 $f$ 是有界变差函数（$f \in \mathrm{BV}[a, b]$）。

2. **Jordan 分解与几乎处处可微**：任何有界变差函数都可分解为两个单调递增函数之差 $f = f_1 - f_2$（例如令 $f_1(x) = V_a^x(f)$，$f_2(x) = V_a^x(f) - f(x)$）。根据**勒贝格单调函数可微性定理**，单调函数在 $[a, b]$ 上几乎处处可微，故 $f$ 也几乎处处可微。

3. **导数属于 $L^1([a, b])$**：对单调递增函数 $f_i$（将其延拓到 $x \gt b$ 时恒等于 $f_i(b)$），考察差商序列 $\varphi_n(x) = n\big(f_i(x + 1/n) - f_i(x)\big) \ge 0$。当 $n \to \infty$ 时，$\varphi_n(x) \to f_i'(x)$ 几乎处处成立。由 **Fatou 引理**：

   $$
   \int_a^b f_i'(x)\,dx \le \liminf_{n \to \infty} \int_a^b \varphi_n(x)\,dx = \liminf_{n \to \infty} n \left( \int_{b}^{b+1/n} f_i(x)\,dx - \int_a^{a+1/n} f_i(x)\,dx \right) \le f_i(b) - f_i(a) \lt \infty
   $$

   因此 $f_1', f_2' \in L^1([a, b])$，进而 $f' = f_1' - f_2' \in L^1([a, b])$。

### 第二步：构造误差函数，将问题归约到“零导数必为常数”

既然已经证明 $f' \in L^1([a, b])$，我们可以合法地定义函数

$$
g(x) = \int_a^x f'(t)\,dt, \qquad x \in [a, b]
$$

由第一部分（充分性）及勒贝格微分定理可知，$g \in \mathrm{AC}[a, b]$ 且 $g'(x) = f'(x)$ 在 $[a, b]$ 上几乎处处成立。

现在考察误差函数 $h(x) = f(x) - g(x)$：

- 由于 $\mathrm{AC}[a, b]$ 是线性空间，故 $h \in \mathrm{AC}[a, b]$；
- $h'(x) = f'(x) - g'(x) = 0$ 在 $[a, b]$ 上几乎处处成立。

要证明 $f(x) - f(a) = \int_a^x f'(t)\,dt$，等价于证明 $h(x) \equiv h(a) = f(a)$。于是整个定理的证明完全归结为以下核心引理：

> **核心引理**：若 $h \in \mathrm{AC}[a, b]$ 且 $h'(x) = 0$ 在 $[a, b]$ 上几乎处处成立，则 $h$ 在 $[a, b]$ 上恒为常数。

（注：康托尔函数恰恰说明，如果把条件中的 $h \in \mathrm{AC}[a, b]$ 弱化为 $h \in \mathrm{BV}[a, b] \cap C[a, b]$，该引理将彻底失效。）

## 核心引理的两条经典证明路径

要证明上述核心引理，实分析中有两条最具代表性的路径：一条依靠 **Vitali 覆盖引理** 做精细的区间拼接估计；另一条通过 **Lusin 条件 (N)** 从测度映射的几何角度一步到位。

### 路径一：Vitali 覆盖引理（构造性区间估计）

固定任意 $c \in (a, b]$，目标证明 $\vert h(c) - h(a)\vert = 0$。

1. **筛选局部小振幅区间**：令 $E = \{x \in (a, c) : h'(x) = 0\}$。由于 $h' = 0$ 几乎处处成立，故 $m(E) = c - a$。 任取 $\varepsilon \gt 0$，并由 $h \in \mathrm{AC}[a, b]$ 确定对应的 $\delta \gt 0$。对每个 $x \in E$，根据导数定义 $\lim_{y \to x^+} \frac{h(y) - h(x)}{y - x} = 0$，存在一族长度任意小的闭区间 $[x, y] \subset [a, c]$，满足

   $$
   \vert h(y) - h(x)\vert \le \varepsilon (y - x)
   $$

2. **Vitali 覆盖提取有限不相交子族**：上述所有闭区间 $[x, y]$ 构成了集合 $E$ 的一个 **Vitali 覆盖**。根据 **Vitali 覆盖引理**，我们可以从中挑出**有限个互不相交**的闭区间 $[x_1, y_1], [x_2, y_2], \dots, [x_n, y_n]$（按从左到右排列：$a \le x_1 \lt y_1 \le x_2 \lt y_2 \le \dots \le x_n \lt y_n \le c$），使得它们几乎覆盖整个 $E$，即未被覆盖的剩余部分总长度小于 $\delta$：

   $$
   (x_1 - a) + \sum_{k=1}^{n-1} (x_{k+1} - y_k) + (c - y_n) \lt \delta
   $$

3. **裂项相消与双边控制**：利用三角不等式将 $\vert h(c) - h(a)\vert$ 拆分为“覆盖区间上的增量”与“空隙区间上的增量”两部分：

   $$
   \vert h(c) - h(a)\vert \le \underbrace{\left( \vert h(x_1) - h(a)\vert + \sum_{k=1}^{n-1} \vert h(x_{k+1}) - h(y_k)\vert + \vert h(c) - h(y_n)\vert \right)}_{\text{空隙区间总长 } \lt \delta \implies \text{由绝对连续性，增量和 } \lt \varepsilon} + \underbrace{\sum_{k=1}^n \vert h(y_k) - h(x_k)\vert}_{\text{由导数为零构造，增量和 } \le \varepsilon \sum (y_k - x_k)}
   $$

   综合两项估计，得到

   $$
   \vert h(c) - h(a)\vert \lt \varepsilon + \varepsilon(c - a) = \varepsilon(1 + c - a)
   $$

   令 $\varepsilon \to 0^+$，即得 $h(c) = h(a)$。

### 路径二：Lusin 条件 (N) 与介值定理（测度几何视角）

这一证明不直接估计端点差值，而是考察像集 $h([a, b])$ 的勒贝格测度：

1. **绝对连续函数满足 Lusin 条件 (N)**（即把零测集映为零测集）：设 $Z \subset [a, b]$ 且 $m(Z) = 0$。对任意 $\varepsilon \gt 0$，取 $\mathrm{AC}$ 定义中的 $\delta \gt 0$。先取包含 $Z$、测度小于 $\delta$ 的相对开集，将其分解为不交的区间分支。用这些总长度小于 $\delta$ 的至多可数个区间的闭包 $[a_k,b_k]$ 覆盖 $Z$，在每个区间上记 $M_k = \sup_{[a_k, b_k]} h$，$m_k = \inf_{[a_k, b_k]} h$（连续函数在闭区间上可达最值，故存在 $u_k, v_k \in [a_k, b_k]$ 使 $M_k - m_k = \vert h(u_k) - h(v_k)\vert$）。由于这些子区间 $[u_k, v_k]$ 的内部互不相交且总长小于 $\delta$，有

   $$
   m^*\big(h(Z)\big) \le \sum_{k=1}^\infty (M_k - m_k) = \sum_{k=1}^\infty \vert h(u_k) - h(v_k)\vert \le \varepsilon
   $$

   令 $\varepsilon \to 0^+$ 即得 $m\big(h(Z)\big) = 0$。

2. **像集测度为零**：将 $[a, b]$ 分解为 $E \cup Z$，其中 $E = \{x \in [a, b] : h'(x) = 0\}$，$Z = [a, b] \setminus E$ 满足 $m(Z) = 0$。

   - 对零测集 $Z$，由上述 Lusin 条件 (N) 得 $m\big(h(Z)\big) = 0$；
   - 对内点集 $E$，固定 $\eta>0$。在每个 $x\in E$ 处取任意小的中心闭区间 $I\subset[a,b]$，使其中每个 $y$ 都满足 $\lvert h(y)-h(x)\rvert\le\eta\lvert y-x\rvert$。于是像区间的长度至多为 $\eta\lvert I\rvert$。由 Vitali 覆盖定理可选出可数个互不相交的此类区间，遗漏的零测集由条件 (N) 处理。故 $m^*(h(E))\le\eta(b-a)$。令 $\eta\downarrow0$，并注意两个端点的像也为零测集，得到整个像集的测度为零。

3. **拓扑连通性锁定常数**：因为 $h$ 连续，$[a, b]$ 是连通紧集，由**介值定理**，$h([a, b])$ 必为实轴上的一个闭区间 $[m, M]$。一个测度为 $0$ 的闭区间只能退化为单点（$m = M$），从而 $h$ 恒为常数。

这一思路进一步引出了实分析中著名的 **Banach–Zarecki 定理**：函数 $f \in \mathrm{AC}[a, b]$ 的充要条件是 $f$ 同时满足**连续**、**有界变差**以及 **Lusin 条件 (N)**（康托尔函数正是因为把零测康托尔集映成了满测区间 $[0, 1]$，破坏了条件 (N)）。

关于证明中用到的 Jordan 分解与全变差估计，可参见[有界变差函数与连续函数空间的对偶](/posts/real-analysis/bounded-variation/)。进一步阅读见 [Terence Tao 的实分析讲义](https://terrytao.wordpress.com/2010/10/16/245a-notes-5-differentiation-theorems/)。
