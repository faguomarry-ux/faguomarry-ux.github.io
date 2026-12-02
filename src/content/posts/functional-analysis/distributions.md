---
title: '广义函数、Dirac 分布与弱导数'
published: 2026-12-02
description: '从紧支集测试函数定义分布，计算斜坡函数和阶跃函数的导数，区分弱导数与分布导数。'
category: '泛函分析'
tags: ['分布理论', '弱导数', 'Sobolev 空间']
series: '函数空间笔记'
seriesOrder: 3
draft: false
---

斜坡函数在原点有一个折角。求一次导数得到阶跃函数，再求一次导数得到 Dirac 分布。这两步都可以通过分部积分来计算，所需的信息是函数在光滑测试函数上的积分。

在泛函分析的框架下，开集 $\Omega \subset \mathbb{R}^n$ 上的广义函数空间 $\mathcal{D}'(\Omega)$，正是光滑紧支集测试函数空间 $\mathcal{D}(\Omega)$ 的**连续对偶空间**。

## 测试函数空间 $\mathcal{D}(\Omega)$：极度光滑的“局部探针”

紧支集让分部积分的边界项消失，无穷次可微则让同一运算能够反复进行。

### 集合定义与标准隆起函数

设 $\Omega \subset \mathbb{R}^n$ 为非空开集。一个函数 $\varphi: \Omega \to \mathbb{K}$（$\mathbb{K}$ 为 $\mathbb{R}$ 或 $\mathbb{C}$）称为**测试函数**，必须同时满足两个苛刻条件：

1. **无穷次可微（$C^\infty(\Omega)$）**：对任意多重指标 $\alpha = (\alpha_1, \dots, \alpha_n) \in \mathbb{N}_0^n$（其中 $\vert \alpha\vert = \alpha_1 + \dots + \alpha_n$），偏导数 $\partial^\alpha \varphi = \frac{\partial^{\vert \alpha\vert}\varphi}{\partial x_1^{\alpha_1}\cdots\partial x_n^{\alpha_n}}$ 均存在且连续；

2. **紧支集（Compact Support）**：定义 $\varphi$ 的支集为非零点集的闭包

   $$
   \mathrm{supp}(\varphi) := \overline{\{ x \in \Omega : \varphi(x) \neq 0 \}}
   $$

   要求 $\mathrm{supp}(\varphi)$ 是包含在 $\Omega$ 内部的**有界闭集（紧集）**。这意味着 $\varphi$ 在靠近边界 $\partial\Omega$ 或无穷远处的某个邻域内恒等于 $0$。

全体此类函数构成的向量空间记作 $\mathcal{D}(\Omega) := C_c^\infty(\Omega)$。解析函数除零外不可能具有紧支集，但 $C^\infty$ 函数可以——最经典的非平凡实例是**标准隆起函数**（Bump Function）：

$$
\rho(x) = \begin{cases} \exp\!\left(-\dfrac{1}{1 - \vert x\vert^2}\right), & \vert x\vert \lt 1 \\ 0, & \vert x\vert \ge 1 \end{cases}
$$

当 $\vert x\vert \to 1^-$ 时，指数项 $\exp\big(-1/(1 - \vert x\vert^2)\big)$ 比任意正幂 $(1-\vert x\vert^2)^m$ 更快地趋于零，使得 $\rho$ 在边界 $\vert x\vert = 1$ 处所有阶导数均为 $0$，从而实现外部恒零区域与内部隆起之间的无缝光滑过渡（$\rho \in \mathcal{D}(\mathbb{R}^n)$ 且 $\mathrm{supp}(\rho) = \{x \in \mathbb{R}^n : \vert x\vert \le 1\}$）。

### $\mathcal{D}(\Omega)$ 上的收敛性拓扑

测试函数空间带有标准的局部凸归纳极限拓扑。检验分布的连续性时，可以使用下述序列收敛判据。

称测试函数序列 $\{\varphi_k\}_{k=1}^\infty \subset \mathcal{D}(\Omega)$ 收敛于 $\varphi \in \mathcal{D}(\Omega)$（记作 $\varphi_k \xrightarrow{\mathcal{D}} \varphi$），**当且仅当**同时满足：

1. **一致紧支集控制**：存在一个**固定的**紧子集 $K \subset \Omega$，使得 $\mathrm{supp}(\varphi)\subset K$，且对所有 $k \ge 1$ 均有 $\mathrm{supp}(\varphi_k) \subset K$（防止函数支集跑向边界或无穷远）；

2. **各阶导数一致收敛**：对任意多重指标 $\alpha \in \mathbb{N}_0^n$，导函数序列 $\partial^\alpha \varphi_k$ 在 $K$ 上一致收敛于 $\partial^\alpha \varphi$：

   $$
   \lim_{k \to \infty} \sup_{x \in K} \big\vert \partial^\alpha \varphi_k(x) - \partial^\alpha \varphi(x)\big\vert = 0
   $$

## 广义函数空间 $\mathcal{D}'(\Omega)$：连续对偶空间

有了测试函数空间及其收敛规则，广义函数便直接作为其连续对偶空间诞生：

> **定义（广义函数 / 分布）**：一个线性泛函 $T: \mathcal{D}(\Omega) \to \mathbb{K}$ 称为 $\Omega$ 上的一个**广义函数**（或**分布**），如果它在 $\mathcal{D}(\Omega)$ 的收敛意义下**序列连续**：
>
> $$
> \varphi_k \xrightarrow{\mathcal{D}} 0 \quad \Longrightarrow \quad \langle T, \varphi_k \rangle \to 0
> $$
>
> 全体此类连续线性泛函按逐点加法和数乘构成的线性空间，即为 $\mathcal{D}(\Omega)$ 的连续对偶空间，记作 $\mathcal{D}'(\Omega)$。

### 等价半范数刻画（分布的局部阶）

上述序列连续性完全等价于如下定量估计：线性泛函 $T \in \mathcal{D}'(\Omega)$ 连续，**当且仅当**对 $\Omega$ 的**每一个紧子集 $K$**，都存在常数 $C_K \ge 0$ 与非负整数 $m_K \in \mathbb{N}_0$，使得对所有满足 $\mathrm{supp}(\varphi) \subset K$ 的 $\varphi \in \mathcal{D}(\Omega)$ 均有

$$
\vert \langle T, \varphi \rangle\vert \le C_K \sum_{\vert \alpha\vert \le m_K} \sup_{x \in K} \vert \partial^\alpha \varphi(x)\vert
$$

如果整数 $m_K$ 可以取成与紧集 $K$ 无关的统一最小非负整数 $m$，则称 $T$ 为**有限阶分布**，其阶数为 $m$。

### 正则广义函数与奇异广义函数

广义函数之所以是经典函数的真正推广，是因为所有局部可积函数都能无损嵌入 $\mathcal{D}'(\Omega)$：

- **正则广义函数（Regular Distributions）**：设 $f \in L_{\mathrm{loc}}^1(\Omega)$（即在每个紧子集 $K \subset \Omega$ 上 $\int_K \vert f(x)\vert \,dx \lt \infty$）。通过积分定义泛函 $T_f$：

  $$
  \langle T_f, \varphi \rangle := \int_\Omega f(x)\varphi(x)\,dx, \qquad \forall \varphi \in \mathcal{D}(\Omega)
  $$

  由于 $\mathrm{supp}(\varphi) = K$ 为紧集，$\vert \langle T_f, \varphi \rangle\vert \le \left(\int_K \vert f(x)\vert \,dx\right) \sup_{x \in K} \vert \varphi(x)\vert$（满足 $m_K = 0$ 的有界条件），故 $T_f \in \mathcal{D}'(\Omega)$。 根据**变分法基本引理（Du Bois-Reymond 引理）**，若 $\int_\Omega f\varphi\,dx = 0$ 对所有 $\varphi \in \mathcal{D}(\Omega)$ 成立，则 $f(x) = 0$ 在 $\Omega$ 上几乎处处成立。因此映射 $f \mapsto T_f$ 是单射，我们将 $L_{\mathrm{loc}}^1(\Omega)$ 典范地视为 $\mathcal{D}'(\Omega)$ 的子空间。

- **奇异广义函数（Singular Distributions）**：$\mathcal{D}'(\Omega)$ 中**不能**写成任何 $L_{\mathrm{loc}}^1(\Omega)$ 函数积分形式的元素。

## Dirac $\delta$ 函数的严格定义

在经典物理学中，点电荷或瞬时脉冲常被非正式地描述为“在 $x = 0$ 处为 $+\infty$、其余处为 $0$ 且总积分为 $1$ 的函数”。在勒贝格积分中，在单个零测点 $\{0\}$ 处修改函数值不改变任何积分，因此满足该性质的经典函数根本不存在。

在分布理论中，Dirac $\delta$ 不再是一个“点态函数”，而是一个**奇异广义函数**：

> **定义（Dirac $\delta$ 分布）**：固定一点 $x_0 \in \Omega$，**Dirac $\delta$ 分布** $\delta_{x_0} \in \mathcal{D}'(\Omega)$ 严格定义为在 $x_0$ 处的**点求值泛函**：
>
> $$
> \langle \delta_{x_0}, \varphi \rangle := \varphi(x_0), \qquad \forall \varphi \in \mathcal{D}(\Omega)
> $$
>
> 当 $x_0 = 0 \in \Omega$ 时，简记为 $\delta$。

### 严格性质验证

1. **连续性与阶数**：对任意紧集 $K \subset \Omega$ 及 $\mathrm{supp}(\varphi) \subset K$，若 $x_0 \notin K$ 则 $\vert \langle \delta_{x_0}, \varphi \rangle\vert = 0$；若 $x_0 \in K$ 则 $\vert \langle \delta_{x_0}, \varphi \rangle\vert = \vert \varphi(x_0)\vert \le \sup_{x \in K} \vert \varphi(x)\vert$。因此 $\delta_{x_0}$ 是**阶数为 $0$** 的连续线性泛函。

2. **弱星收敛近似（磨光逼近）**：取归一化标准隆起函数 $\rho_\varepsilon(x) = \varepsilon^{-n}\rho(x/\varepsilon)$（调整常数使 $\int_{\mathbb{R}^n} \rho(x)\,dx = 1$）。对每个 $\varepsilon \gt 0$，$T_{\rho_\varepsilon}$ 都是光滑的正则广义函数。当 $\varepsilon \to 0^+$ 时，对任意 $\varphi \in \mathcal{D}(\mathbb{R}^n)$ 均有

   $$
   \langle T_{\rho_\varepsilon}, \varphi \rangle = \int_{\mathbb{R}^n} \rho_\varepsilon(x)\varphi(x)\,dx \xrightarrow{\varepsilon \to 0^+} \varphi(0) = \langle \delta, \varphi \rangle
   $$

   这说明正则广义函数列 $T_{\rho_\varepsilon}$ 在 $\mathcal{D}'(\mathbb{R}^n)$ 的**弱星拓扑**下严格收敛于奇异分布 $\delta$。

## 广义导数与弱导数的严格定义

对偶框架最大的威力在于**将求导运算从不光滑的对象转移到无穷次可微的测试函数身上**。

### 广义导数（分布导数，Distributional Derivative）

假设 $f \in C^1(\Omega)$ 且 $\varphi \in \mathcal{D}(\Omega)$。因为 $\varphi$ 在 $\Omega$ 的某个紧子集 $K$ 之外恒为零，在 $\Omega$ 内做分部积分时所有边界项全部消失：

$$
\langle T_{\partial_i f}, \varphi \rangle = \int_\Omega \frac{\partial f}{\partial x_i}(x)\varphi(x)\,dx = -\int_\Omega f(x)\frac{\partial \varphi}{\partial x_i}(x)\,dx = -\langle T_f, \partial_i \varphi \rangle
$$

若 $f$ 具有相应阶数的连续偏导数，重复 $\vert \alpha\vert$ 次，便得到启发性恒等式 $\langle T_{\partial^\alpha f}, \varphi \rangle = (-1)^{\vert \alpha\vert}\langle T_f, \partial^\alpha \varphi \rangle$。

> **定义（广义导数）**：对**任意**广义函数 $T \in \mathcal{D}'(\Omega)$ 与任意多重指标 $\alpha \in \mathbb{N}_0^n$，定义 $T$ 的 $\alpha$ 阶**广义导数** $\partial^\alpha T$ 为如下线性泛函：
>
> $$
> \langle \partial^\alpha T, \varphi \rangle := (-1)^{\vert \alpha\vert} \langle T, \partial^\alpha \varphi \rangle, \qquad \forall \varphi \in \mathcal{D}(\Omega)
> $$

- 对每个多重指标 $\alpha$，映射 $\varphi\mapsto\partial^\alpha\varphi$ 在测试函数空间上连续，且保持支集包含关系。将它与 $T$ 复合并乘以 $(-1)^{\lvert\alpha\rvert}$，仍得到一个分布。因此每个分布都具有任意阶分布导数。

### 弱导数（Weak Derivative）与广义导数的精确区分

在偏微分方程和 Sobolev 空间理论中，**弱导数**是比一般**广义导数**更强的概念：它要求求导后的结果依然留在正则广义函数（局部可积函数）的范畴内。

> **定义（弱导数）**：设 $u \in L_{\mathrm{loc}}^1(\Omega)$ 为局部可积函数。如果存在另一个局部可积函数 $v \in L_{\mathrm{loc}}^1(\Omega)$，使得正则广义函数 $T_u$ 的 $\alpha$ 阶广义导数恰好等于 $T_v$（即 $\partial^\alpha T_u = T_v$），换言之对所有 $\varphi \in \mathcal{D}(\Omega)$ 都有
>
> $$
> \int_\Omega u(x)\,\partial^\alpha \varphi(x)\,dx = (-1)^{\vert \alpha\vert} \int_\Omega v(x)\varphi(x)\,dx
> $$
>
> 则称函数 $v$ 为 $u$ 的 $\alpha$ 阶**弱导数**（在几乎处处相等意义下唯一）。

若进一步要求 $u \in L^p(\Omega)$ 且所有 $\vert \alpha\vert \le k$ 阶弱导数均属于 $L^p(\Omega)$，便构成了著名的 **Sobolev 空间 $W^{k,p}(\Omega)$**。

### 两个递进求导算例：看清“弱导数”与“广义导数”的边界

以一维区间 $\Omega = \mathbb{R}$ 上的两个典型函数为例：

1. **斜坡函数 $u(x) = \max\{x, 0\}$（存在弱导数）**： 该函数连续但在 $x = 0$ 处有尖角，经典导数在 $0$ 点不存在。计算其一阶广义导数：

   $$
   \langle u', \varphi \rangle = -\int_{-\infty}^{\infty} \max\{x, 0\}\,\varphi'(x)\,dx = -\int_0^\infty x\varphi'(x)\,dx = -\big[x\varphi(x)\big]_0^\infty + \int_0^\infty \varphi(x)\,dx = \int_{-\infty}^\infty H(x)\varphi(x)\,dx
   $$

   其中 $H(x) = \mathbf{1}_{[0, \infty)}(x)$ 为 Heaviside 阶跃函数。因为 $H \in L_{\mathrm{loc}}^1(\mathbb{R})$，所以 **$u$ 拥有弱导数 $u' = H$**。

2. **Heaviside 阶跃函数 $H(x) = \mathbf{1}_{[0, \infty)}(x)$（仅有广义导数，无弱导数）**： 对阶跃函数 $H$ 再求一次导（即斜坡函数 $u$ 的二阶广义导数）：

   $$
   \langle H', \varphi \rangle = -\langle H, \varphi' \rangle = -\int_0^\infty \varphi'(x)\,dx = -\Big(\lim_{x \to +\infty}\varphi(x) - \varphi(0)\Big) = \varphi(0) = \langle \delta_0, \varphi \rangle
   $$

   由于 $\delta_0$ 是奇异分布，不能由任何局部可积函数积分表示，因此 **$H$ 不存在 Sobolev 意义下的弱导数**，但它在 $\mathcal{D}'(\mathbb{R})$ 中拥有完全严格的**广义导数 $H' = \delta_0$**。

## 三层导数与函数空间对比总览

| **概念层级** | **所属空间** | **作用对象** | **导数存在条件** | **斜坡函数 max{x,0}** | **阶跃函数 H(x)** | **Dirac δ0** |
| --- | --- | --- | --- | --- | --- | --- |
| **经典导数** | 逐点可微的函数 | 逐点函数值 $u(x)$ | 在所考察的点，差商极限存在 | 仅在 $x \neq 0$ 存在 | $x = 0$ 处不连续不可微 | 不存在 |
| **弱导数** | Sobolev 空间 $W^{k,p}(\Omega)$ | 局部可积函数 $u \in L_{\mathrm{loc}}^1$ | 广义导数必须仍是 $L_{\mathrm{loc}}^1$ 函数 | **存在**（等于 $H(x)$） | **不存在**（导数溢出 $L_{\mathrm{loc}}^1$） | 不适用 |
| **广义导数** | 分布空间 $\mathcal{D}'(\Omega)$ | 连续线性泛函 $T \in \mathcal{D}'(\Omega)$ | **无条件存在（无穷次可微）** | **存在**（$T_H$） | **存在**（$\delta_0$） | **存在**（$\langle \delta_0', \varphi \rangle = -\varphi'(0)$） |

关于连续线性泛函的范数和典范配对，参见[对偶空间与对偶算子](/posts/functional-analysis/dual-spaces/)。
