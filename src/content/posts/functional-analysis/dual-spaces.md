---
title: '对偶空间与对偶算子：从价目表到积分与微分'
published: 2026-12-02
description: '从价格向量理解线性泛函，用高频振荡辨认连续性，再计算 Volterra 积分算子和一阶微分算子的对偶。'
category: '泛函分析'
tags: ['对偶空间', '有界线性泛函', '对偶算子']
series: '函数空间笔记'
seriesOrder: 2
draft: false
---

同一辆购物车，换一张价目表，结账金额就会改变。把购物车的数量写成向量，每张价目表便给出一个线性泛函。到了函数空间，积分和点求值也能扮演价目表的角色，只是这时需要说明泛函相对于哪个范数连续。

## 线性泛函与对偶范数

设 $V$ 是数域 $\mathbb{K}$（通常为实数域 $\mathbb{R}$ 或复数域 $\mathbb{C}$）上的线性空间。一个映射 $f: V \to \mathbb{K}$ 若对任意 $u, v \in V$ 和任意标量 $\alpha, \beta \in \mathbb{K}$ 满足线性条件

$$
f(\alpha u + \beta v) = \alpha f(u) + \beta f(v)
$$

则称 $f$ 为 $V$ 上的一个**线性泛函**（Linear Functional）。

$V$ 上全体线性泛函构成的集合记为 $V^\#$（有限维中常直接记为 $V^*$）：

$$
V^\# := \{ f: V \to \mathbb{K} \mid f \text{ 为线性映射} \}
$$

在其上定义**逐点加法**与**数乘**：

$$
(f + g)(v) := f(v) + g(v), \qquad (\alpha f)(v) := \alpha \cdot f(v), \qquad \forall v \in V
$$

则 $V^\#$ 自身也构成数域 $\mathbb{K}$ 上的一个线性空间，称为 $V$ 的**代数对偶空间**。

### 连续（拓扑）对偶空间（Continuous / Topological Dual Space）

在赋范空间 $X$ 上，还要问泛函怎样响应趋于零的扰动。

一个线性泛函 $f: X \to \mathbb{K}$ 称为**有界的**（等价于**处处连续**），如果存在常数 $M \ge 0$，使得对所有 $x \in X$ 均有

$$
\vert f(x)\vert \le M \Vert x\Vert_X
$$

$X$ 上全体**连续（有界）线性泛函**构成的集合，称为 $X$ 的**连续对偶空间**（在泛函分析中简称**对偶空间**），记作 $X^*$：

$$
X^* := \{ f: X \to \mathbb{K} \mid f \text{ 线性且连续} \}
$$

- **对偶范数（算子范数）**：在 $X^*$ 上赋予如下范数，衡量“测量仪器的最大放大倍数”：

  $$
  \Vert f\Vert_{X^*} := \sup_{\Vert x\Vert_X \le 1} \vert f(x)\vert = \sup_{x \neq 0} \frac{\vert f(x)\vert}{\Vert x\Vert_X}
  $$

- **自动完备性定理**：只要数域 $\mathbb{K}$ 完备（$\mathbb{R}$ 或 $\mathbb{C}$），无论原空间 $X$ 是否完备，其对偶空间 $(X^*, \Vert \cdot\Vert_{X^*})$ **是 Banach 空间**。

- **有限维情形**：当 $\dim X \lt \infty$ 时，所有线性泛函自动连续，因此代数对偶与连续对偶完全重合（$X^\# = X^*$）。

## 购物车与价格向量

你推着一辆购物车，里面装的商品数量可以写成一个三维列向量：

$$
v = \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 2\text{ 个苹果} \\ 1\text{ 杯咖啡} \\ 3\text{ 本书} \end{pmatrix} \in V
$$

把商品数量允许取任意实数，就得到一个线性模型 $V=\mathbb{R}^3$。实际购物车对应其中坐标为非负整数的向量。

### 线性泛函 $f: V \to \mathbb{R}$：收银台的“价目表”

什么是从 $V$ 映到标量域 $\mathbb{R}$ 的**线性泛函**？它就是商店的**计价规则（价目表）**。

假设苹果 $5$ 元/个、咖啡 $20$ 元/杯、书 $50$ 元/本。这张价目表就是一个映射 $f$：你把购物车 $v$ 推过收银台，它给出一个**实数（总金额）**：

$$
f(v) = 5x_1 + 20x_2 + 50x_3 = 5(2) + 20(1) + 50(3) = 180\text{ 元} \in \mathbb{R}
$$

为什么说它是**线性**的？因为收银台满足两条常识：

- **可加性**：两车商品合在一起结账，等于分开结账再相加，$f(u + v) = f(u) + f(v)$；
- **齐次性**：商品数量翻倍，总价也翻倍，$f(2v) = 2f(v)$。

### 为什么所有价目表自己也构成一个线性空间 $V^*$？

商店里不止有一张价目表：

- $f$ 是**商品基础价目表**：$f(v) = 5x_1 + 20x_2 + 50x_3$；
- $g$ 是**包装费价目表**（苹果不收费，咖啡杯 $2$ 元，书封套 $3$ 元）：$g(v) = 0x_1 + 2x_2 + 3x_3$。

我们可以对“计价规则”本身做**逐点加法**和**数乘**：

- **相加（$f + g$）**：把基础价和包装费合并成一张“含包装总价表”，对任意购物车 $v$，规定 $(f + g)(v) := f(v) + g(v) = 5x_1 + 22x_2 + 53x_3$；
- **数乘（$0.8f$）**：全场打八折，诞生一张“促销价目表”，$(0.8f)(v) := 0.8 \cdot f(v) = 4x_1 + 16x_2 + 40x_3$。

所有这些合法的“价目表”全体，按上述加法和数乘构成的新线性空间，就是 $V$ 的**对偶空间 $V^*$**。

### 固定购物车以后，谁是输入？

结账要给出两样东西：一张价目表 $f$ 和一辆购物车 $v$。记号 $\langle f,v\rangle=f(v)$ 把这两个输入都写了出来，称为**典范配对**。先固定其中一个，看看另一个可以怎样变化。

| 固定什么 | 可以改变什么 | 得到的映射 |
| --- | --- | --- |
| 价目表 $f=(5,20,50)$ | 购物车 $x=(x_1,x_2,x_3)$ | $x\mapsto 5x_1+20x_2+50x_3$ |
| 购物车 $v=(2,1,3)$ | 价目表 $p=(p_1,p_2,p_3)$ | $p\mapsto 2p_1+p_2+3p_3$ |

看第二行。把基础价目表 $f$ 放进去，读数是 $180$ 元。换成包装费价目表 $g=(0,2,3)$，同一辆车的读数是 $11$ 元。换成合并价目表 $f+g$，读数便是 $191$ 元。于是这辆车本身确定了一条规则，专门接收价目表并返回一个数。把这条规则记为 $\hat v$，就有 $\hat v(f)=f(v)$。

为什么能写 $\hat v\in V^{**}$？按定义，$V^{**}=(V^*)^*$ 的元素必须是以 $V^*$ 为定义域的连续线性泛函。对任意 $f,g\in V^*$ 和标量 $\alpha,\beta$，

$$
\hat v(\alpha f+\beta g)=(\alpha f+\beta g)(v)
=\alpha f(v)+\beta g(v),\qquad
\lvert\hat v(f)\rvert=\lvert f(v)\rvert\le\lVert v\rVert\,\lVert f\rVert .
$$

前一个等式给出线性，后一个估计给出连续性。把每个 $v$ 都这样送到 $\hat v$，便得到**典范映射** $J_V:V\to V^{**}$。“典范”在这里有具体含义：只要会算 $f(v)$，就能写出 $J_V(v)$，无需先选择基或内积。

## 对偶算子与矩阵转置

给定有界线性算子 $T:V\to W$。手里有一张给 $W$ 中物品计价的表 $g\in W^*$，现在要给 $v\in V$ 计价。可以先算 $Tv\in W$，再查 $g$，得到 $g(Tv)$。对每个 $v$ 都能如此计价，便得到一整张适用于 $V$ 的新表 $g\circ T$。它是线性的，且 $\lvert g(Tv)\rvert\le\lVert g\rVert\,\lVert T\rVert\,\lVert v\rVert$，所以属于 $V^*$。

这里有两层映射。固定 $g$ 后，$T^*g$ 接收向量 $v$，返回一个数；把 $g$ 也允许改变，$T^*$ 就接收一张表，返回另一张表。因此它的箭头是 $T^*:W^*\to V^*$。这叫作沿 $T$ **拉回**泛函，即使 $T$ 没有逆映射，复合 $g\circ T$ 也有意义。用配对记号，两种计价顺序写成同一个等式：

$$
\langle T^*g,v\rangle_V=(T^*g)(v)=g(Tv)=\langle g,Tv\rangle_W .
$$

等号左端用新表给原来的 $v$ 计价，右端用原表给转换后的 $Tv$ 计价。下标提示在哪个空间里求值。记号 $\mathcal L(V,W)$ 表示所有从 $V$ 到 $W$ 的有界线性算子组成的空间。

同一套记号也能算成本。面包坊先把成品数量换成原料用量，再按原料单价计费。两步合在一起，就得到成品的单位成本。

### 线性映射 $T: V \to W$（从成品数量到原料用量）

- $V = \mathbb{R}^2$ 是**成品数量空间**：$v = \begin{pmatrix} v_1 \\ v_2 \end{pmatrix}$ 表示生产 $v_1$ 个面包、$v_2$ 个蛋糕。
- $W = \mathbb{R}^2$ 是**原料用量空间**：$w = \begin{pmatrix} w_1 \\ w_2 \end{pmatrix}$ 表示消耗 $w_1$ kg 面粉、$w_2$ kg 糖。

假设配方如下：$1$ 个面包需要 $0.5$ kg 面粉 $+ 0.1$ kg 糖；$1$ 个蛋糕需要 $0.3$ kg 面粉 $+ 0.4$ kg 糖。这个“根据订单算原料”的线性映射 $T: V \to W$ 用矩阵 $A$ 表示为：

$$
w = Tv = Av = \begin{pmatrix} 0.5 & 0.3 \\ 0.1 & 0.4 \end{pmatrix} \begin{pmatrix} v_1 \\ v_2 \end{pmatrix}
$$

### 对偶映射 $T^*: W^* \to V^*$（从原料单价倒推成品成本）

现在市场上给出了一张**原料价目表** $g \in W^*$：面粉 $10$ 元/kg，糖 $20$ 元/kg。在坐标下，价目表写成**行向量** $g = \begin{pmatrix} 10 & 20 \end{pmatrix}$。

烘焙坊老板想知道：**每生产 $1$ 个面包和 $1$ 个蛋糕，各自的原料成本是多少？** 这等价于把“原料价目表 $g \in W^*$”反推成一张“成品成本价目表 $T^* g \in V^*$”。

计算生产 $v = \begin{pmatrix} v_1 \\ v_2 \end{pmatrix}$ 的总原料成本：

$$
(T^* g)(v) = g(Av) = \begin{pmatrix} 10 & 20 \end{pmatrix} \begin{pmatrix} 0.5 & 0.3 \\ 0.1 & 0.4 \end{pmatrix} \begin{pmatrix} v_1 \\ v_2 \end{pmatrix} = \begin{pmatrix} 7 & 11 \end{pmatrix} \begin{pmatrix} v_1 \\ v_2 \end{pmatrix}
$$

算出来的行向量 $\begin{pmatrix} 7 & 11 \end{pmatrix}$ 就是面包（$7$ 元/个）和蛋糕（$11$ 元/个）的**单位成本价目表**！

例如，做两个面包和一个蛋糕，按配方共用 $1.3$ kg 面粉和 $0.6$ kg 糖。按原料表算是 $10\times1.3+20\times0.6=25$ 元，按成品表算是 $2\times7+1\times11=25$ 元。这就是上面配对等式的两端。

- **无内积时（只有基）**：在选定商品单位（基）后，$V$ 里的向量写成列向量，$V^*$ 里的泛函写成行向量。上面的计算 $g A$ 如果硬要把行向量 $g$ 竖起来写成列向量 $g^T$，就必须写成 $(A^T g^T)^T$——**矩阵转置 $A^T$ 就是这么来的**。
- **复 Hilbert 空间中的伴随**。若内积取 $\langle u,v\rangle=v^H u$，则 $\langle Au,v\rangle=\langle u,A^H v\rangle$。因而在标准正交基下，Hilbert 伴随的矩阵为共轭转置 $A^H=\overline A^T$。在代数对偶基下，线性泛函的拉回仍由普通转置 $A^T$ 表示。

### 两个算子接起来，为什么拉回的次序会倒过来？

设还有一个有界线性算子 $S:W\to U$。状态依次经过 $V\to W\to U$。要把终点处的泛函 $h\in U^*$ 拉回起点，先沿最后一段得到 $S^*h\in W^*$，再沿第一段得到 $T^*(S^*h)\in V^*$。在任意 $v\in V$ 上检验，两种写法都给出 $h(S(Tv))$，故

$$
(S\circ T)^*=T^*\circ S^* .
$$

这就是**反变性**在复合运算中的表现。再对 $T^*$ 取一次对偶，得到的箭头 $T^{**}:V^{**}\to W^{**}$ 与 $T$ 同向。它怎样作用在一辆固定的车 $J_V(v)$ 上？取任意 $g\in W^*$，逐次使用求值的定义：

$$
\big(T^{**}(J_V(v))\big)(g)
=J_V(v)(T^*g)=(T^*g)(v)=g(Tv)=J_W(Tv)(g).
$$

两端对每个 $g$ 的读数相同，所以 $T^{**}(J_V(v))=J_W(Tv)$。换言之，先转换状态再嵌入二次对偶，与先嵌入再用 $T^{**}$ 转换，得到同一个元素。这个等式对任意赋范空间上的有界线性算子都成立。

### 自反性多要求了什么？

上面的构造从一个已知的 $v$ 出发。现在倒过来，别人给你一个 $\Phi\in V^{**}$，也就是一条给泛函打分的连续线性规则。能否找到**同一个** $v\in V$，使它对**每个** $f\in V^*$ 都给出正确的读数？量词的次序很重要：

$$
\forall\,\Phi\in V^{**},\quad \exists\,v\in V,\quad
\forall\,f\in V^*,\qquad \Phi(f)=f(v).
$$

对赋范空间，Hahn–Banach 定理给出 $\lVert J_V(v)\rVert=\lVert v\rVert$，所以 $J_V$ 是等距嵌入。特别地，两辆不同的车总能用某张价目表区分开，能代表 $\Phi$ 的 $v$ 至多有一个。上面的量词陈述额外要求每个 $\Phi$ 都能找到这样的 $v$，也就是 $J_V$ **满射**。这时称 $V$ **自反**。

在三种商品的例子里，可以亲手把这辆车找出来。让 $e_i^*$ 表示只给第 $i$ 件商品标价一元、其余两件标价零的表。给定 $\Phi$，逐张读出 $v_i=\Phi(e_i^*)$。任意价目表都可写成 $p=p_1e_1^*+p_2e_2^*+p_3e_3^*$，于是

$$
\Phi(p)=p_1v_1+p_2v_2+p_3v_3=p(v).
$$

这就复原了 $v=(v_1,v_2,v_3)$。对任意有限维赋范空间，选一组对偶基都能作同样的复原。无穷维中，两种情形都会出现。例如 $L^p(0,1)$ 在 $1<p<\infty$ 时自反，两次对偶表示所用的指数依次为 $p,q,p$，其中 $1/p+1/q=1$。

**一个找不到代表函数的例子。** 取 $V=C[0,1]$，由 Riesz 表示定理，$V^*$ 的元素可写成有限符号测度 $\mu$（这里取实数域）。一个连续函数 $u$ 给出的读数是 $J_V(u)(\mu)=\int u\,d\mu$。现在换一条读数规则，只问测度在原点放了多少质量，即 $\Phi(\mu)=\mu(\{0\})$。这条规则线性，且 $\lvert\Phi(\mu)\rvert\le\lVert\mu\rVert_{\mathrm{TV}}$，所以确实属于 $V^{**}$。

假设某个连续函数 $u$ 能代表它。依次代入各点的单位点质量 $\delta_x$，就必须有 $u(x)=\int u\,d\delta_x=\Phi(\delta_x)$。在 $x=0$ 处读数为 $1$，在每个 $x>0$ 处读数都为 $0$，与 $u$ 在原点连续矛盾。这给出了一个具体的 $\Phi\notin J_V(V)$。同一论证以左端点代替原点，适用于任意 $a<b$ 的 $C[a,b]$。可见“取两次对偶，箭头恢复原方向”总是成立，而“每个二次对偶元素都能由原空间中的元素表示”需要自反性。

## 高频振荡怎样检验连续性

设 $X$ 是区间 $[0, 1]$ 上所有连续可微函数构成的空间，我们用最大振幅（上确界范数）来衡量函数的大小：

$$
\Vert u\Vert_\infty = \max_{x \in [0, 1]} \vert u(x)\vert
$$

比较积分泛函 $\Lambda_1(u)=\int_0^1 u(x)\,dx$ 与中点求导泛函 $\Lambda_2(u)=u'(1/2)$。前者满足 $\lvert\Lambda_1(u)\rvert\le\lVert u\rVert_\infty$。为了检验后者，取

$$
u_n(x) = \frac{1}{\sqrt{n}} \sin\big(n(x - 0.5)\big)
$$

此时 $\lVert u_n\rVert_\infty\le n^{-1/2}\to0$，而 $\Lambda_2(u_n)=\sqrt n$。可见中点求导属于这个空间的代数对偶。若改用 $\lVert u\rVert_\infty+\lVert u'\rVert_\infty$ 衡量输入，它也成为连续线性泛函。

## 弱收敛与弱星收敛

Hahn–Banach 定理保证连续线性泛函能区分赋范空间中的点。在 $X$ 中，$x_n$ 弱收敛到 $x$ 的条件是每个 $f\in X^*$ 都满足 $f(x_n)\to f(x)$。在 $X^*$ 中，$f_n$ 弱星收敛到 $f$ 的条件是每个 $x\in X$ 都满足 $f_n(x)\to f(x)$。Banach–Alaoglu 定理给出 $X^*$ 的闭单位球在弱星拓扑下的紧性。

用前面的记号，$f_n(x)=J_X(x)(f_n)$。因此在 $X^*$ 上检验弱星收敛，只需用 $J_X(X)$ 中的元素测试；检验弱收敛则要用 $X^{**}$ 中的所有元素测试。若 $X$ 自反，这两组测试恰好一致。

[用测试来理解弱收敛](/posts/functional-analysis/weak-convergence/) 给出了标准正交基的例子。

## 函数空间的对偶

设 $1 \lt p \lt \infty$，且 $\frac{1}{p} + \frac{1}{q} = 1$。在 $L^p([0, 1])$ 中，函数的大小由 $p$ 次方积分 $\Vert u\Vert_p = \left(\int_0^1 \vert u(x)\vert^p\,dx\right)^{1/p}$ 衡量。

### 用幂函数尖峰测试 $L^p$ 的容忍度

考虑在 $x = 0$ 附近发散的幂函数 $u(x) = x^{-\alpha}$（$\alpha \gt 0$）。它什么时候属于 $L^p([0, 1])$？计算积分：

$$
\int_0^1 \vert u(x)\vert^p\,dx = \int_0^1 x^{-p\alpha}\,dx \lt \infty \quad \Longleftrightarrow \quad p\alpha \lt 1 \quad \Longleftrightarrow \quad \alpha \lt \frac{1}{p}
$$

类似地，$v(x)=x^{-\beta}$ 属于 $L^q(0,1)$ 当且仅当 $\beta<1/q$。Hölder 不等式给出 $\lvert\int uv\rvert\le\lVert u\rVert_p\lVert v\rVert_q$，而 $L^p$ 对偶表示定理保证每个连续线性泛函都能且只能由一个这样的 $L^q$ 元素表示（按几乎处处相等识别）。幂函数可以展示阈值，但不能单靠测试这族函数证明表示定理。

**具体数值例子**：取 $p = 3$，则 $q = \frac{3}{2}$。

* $L^3([0, 1])$ 允许类似 $u(x) = x^{-0.3}$ 的尖峰（因为 $0.3 \lt \frac{1}{3}$）；
* 它的对偶空间 $L^{3/2}([0, 1])$ 拥有更大的尖峰预算，允许类似 $v(x) = x^{-0.6}$ 的更强尖峰（因为 $0.6 \lt \frac{2}{3}$），两者乘积 $x^{-0.9}$ 在 $[0, 1]$ 上依然可积。

当 $p=1$ 时，对偶为 $L^\infty(0,1)$。以某个勒贝格点 $x_0\in(0,1)$ 为左端点，取宽为 $1/n$、高为 $n$ 的矩形脉冲。充分大的 $n$ 下，它的 $L^1$ 范数恒为一，与局部可积权重 $v$ 的配对是 $v$ 在该区间上的平均值，趋于 $v(x_0)$。有界泛函因此对几乎处处的权重值给出同一上界。

在 $C[0,1]$ 中，点求值 $u\mapsto u(1/2)$ 连续，却无法由任何 $L^1$ 密度表示。取高为一、以 $1/2$ 为中心且支集逐渐缩小的三角形函数，点求值恒为一，而对任何固定 $L^1$ 密度的积分趋于零。把积分推广为关于测度的积分后，点求值恰好对应 Dirac 测度。详细的表示定理见[有界变差函数与连续函数空间的对偶](/posts/real-analysis/bounded-variation/)。

### 常见空间速查

| **原空间 X** | **对偶空间 X∗（具体化身）** | **典范配对 ⟨f,x⟩** | **对偶空间范数 ∥f∥X∗** | **是否自反（典范映射是否满射）** |
| --- | --- | --- | --- | --- |
| **有限维 $\mathbb{K}^n$** | $\mathbb{K}^n$（行向量空间） | $\sum_{i=1}^n y_i x_i$ | 取决于原空间范数（如 $l^p \leftrightarrow l^q$） | **是** |
| **Hilbert 空间 $H$** | $H$ 自身（共轭同构） | 内积 $\langle x, y \rangle_H$ | $\Vert y\Vert_H$ | **是** |
| **$L^p(\Omega)$**（$1 \lt p \lt \infty$） | $L^q(\Omega)$（$\frac{1}{p} + \frac{1}{q} = 1$） | $\displaystyle\int_\Omega g(x)u(x)\,dx$ | $\Vert g\Vert_{L^q}$ | **是** |
| **$L^1([0,1])$**（勒贝格测度） | $L^\infty([0,1])$ | $\displaystyle\int_0^1 g(x)u(x)\,dx$ | $\Vert g\Vert_{L^\infty}$（本质上确界） | **否**（$(L^\infty)^* \supsetneq L^1$） |
| **$C[a, b]$**（配备 $\Vert \cdot\Vert_\infty$） | $\mathrm{NBV}[a, b]$（或 Borel 测度 $\mathcal{M}[a, b]$） | $\displaystyle\int_a^b u(x)\,dg(x)$ | 全变差 $V_a^b(g)$ | **否** |
| **数列空间 $c_0$**（趋于 $0$） | $\ell^1$（绝对可和数列） | $\sum_{n=1}^\infty y_n x_n$ | $\sum_{n=1}^\infty \vert y_n\vert$ | **否**（$(\ell^1)^* = \ell^\infty = c_0^{**}$） |

## Volterra 积分算子的对偶

以下算子例子均在实函数空间中讨论。

取 $1 \lt p \lt \infty$，共轭指数 $q$ 满足 $\frac{1}{p} + \frac{1}{q} = 1$。设原空间与目标空间均为 $X = Y = L^p([0, 1])$，则它们的连续对偶空间均为 $X^* = Y^* = L^q([0, 1])$，对偶配对为标准积分：

$$
\langle g, u \rangle = \int_0^1 g(x)u(x)\,dx, \qquad u \in L^p([0, 1]),\; g \in L^q([0, 1])
$$

考虑 $L^p([0, 1])$ 上的**变上限积分算子（Volterra 积分算子）** $T: L^p([0, 1]) \to L^p([0, 1])$：

$$
(Tu)(x) = \int_0^x u(t)\,dt, \qquad x \in [0, 1]
$$

### 逐步推导 $T^*$ 的表达式

任取 $u \in L^p([0, 1])$ 和 $g \in L^q([0, 1])$，写出右端配对 $\langle g, Tu \rangle$：

$$
\langle g, Tu \rangle = \int_0^1 g(x) (Tu)(x)\,dx = \int_0^1 g(x) \left( \int_0^x u(t)\,dt \right) dx
$$

- **第一步：识别二重积分区域**。外层变量 $x \in [0, 1]$，内层变量 $t \in [0, x]$，因此积分区域是平面上的下三角形区域：

  $$
  \Delta = \big\{ (x, t) \in [0, 1]^2 : 0 \le t \le x \le 1 \big\}
  $$

- **第二步：应用 Fubini 定理交换积分次序**。由于 $\vert g(x)u(t)\vert$ 在 $[0, 1]^2$ 上可积（由 Hölder 不等式保证），先对 $x$ 积分、再对 $t$ 积分时，固定 $t \in [0, 1]$，变量 $x$ 的范围变为 $[t, 1]$：

  $$
  \langle g, Tu \rangle = \iint_{\Delta} g(x)u(t)\,dx\,dt = \int_0^1 u(t) \left( \int_t^1 g(x)\,dx \right) dt
  $$

- **第三步：变量重命名与对比**。把哑变量 $t$ 和 $x$ 互换名称，上式改写为：

  $$
  \langle g, Tu \rangle = \int_0^1 \left( \int_x^1 g(t)\,dt \right) u(x)\,dx = \langle T^* g, u \rangle
  $$

由此直接读出对偶算子 $T^*: L^q([0, 1]) \to L^q([0, 1])$ 的具体表达式：

$$
(T^* g)(x) = \int_x^1 g(t)\,dt
$$

### 推广与矩阵转置的类比

将上述推导推广到一般的 **Fredholm 积分算子** $(Tu)(x) = \int_0^1 K(x, t)u(t)\,dt$，若实值核 $K$ 有界可测，交换积分次序后立刻得到：

$$
(T^* g)(x) = \int_0^1 K(t, x)g(t)\,dt
$$

- 积分核 $K(x, t)$ 变成了 $K(t, x)$，这正是离散情形下矩阵元素 $A_{ij}$ 变成 $A_{ji}$（矩阵转置 $A^T$）的连续版本；
- Volterra 算子的核函数 $K(x, t) = \mathbf{1}_{\{t \le x\}}$ 对应**下三角矩阵**，其对偶算子核函数 $K(t, x) = \mathbf{1}_{\{x \le t\}}$ 恰好对应**上三角矩阵**（积分区间从 $[0, x]$ 翻转为 $[x, 1]$）。

## 微分算子的对偶与端点条件

微分算子在 $L^p([0, 1])$ 上是**无界算子**（高频正弦波 $\sin(nx)$ 的 $L^p$ 范数有界，但导数 $n\cos(nx)$ 的范数趋于无穷），因此必须指定一个在 $L^p([0, 1])$ 中稠密的定义域 $D(T)$。

设 $X = Y = L^p([0, 1])$（$1 \lt p \lt \infty$），定义一阶微分算子 $Tu = u'$，其定义域带有**左端点零边界条件**：

$$
D(T) = \big\{ u \in W^{1,p}(0, 1) : u(0) = 0 \big\}
$$

其中 $W^{1,p}(0, 1)$ 是 Sobolev 空间（包含所有 $u \in L^p$ 且弱导数 $u' \in L^p$ 的绝对连续函数）。

按无界对偶算子的标准定义，一个函数 $g \in L^q([0, 1])$ 属于对偶算子的定义域 $D(T^*)$，**当且仅当**线性泛函 $u \mapsto \langle g, Tu \rangle$ 在 $D(T)$ 上关于 $L^p$ 范数有界（即存在常数 $C \gt 0$，使 $\vert \langle g, Tu \rangle\vert \le C\Vert u\Vert_p$ 对所有 $u \in D(T)$ 成立）。

若 $g\in D(T^*)$，由 $D(T)$ 的稠密性和 $L^p$ 的对偶表示，存在 $w\in L^q$，使所有 $u\in D(T)$ 均满足 $\int gu'=\int wu$。先取紧支集光滑的 $u$，弱导数的定义就给出 $g'=-w$。于是 $g\in W^{1,q}$，可以用绝对连续代表元作分部积分。

  $$
  \langle g, Tu \rangle = g(1)u(1) - \int_0^1 g'(x) u(x)\,dx
  $$

  由于 $\left\vert \int_0^1 g'(x) u(x)\,dx\right\vert \le \Vert g'\Vert_q \Vert u\Vert_p$ 已经关于 $\Vert u\Vert_p$ 有界，要使整个右端项对所有 $u \in D(T)$ 都满足 $\vert \langle g, Tu \rangle\vert \le C \Vert u\Vert_p$，边界项 $g(1)u(1)$ 必须被 $C\Vert u\Vert_p$ 控制。

  构造函数序列 $u_n(x) = x^n \in D(T)$（满足 $u_n(0) = 0$ 且 $u_n(1) = 1$）：当 $n \to \infty$ 时，$\Vert u_n\Vert_p = (np + 1)^{-1/p} \to 0$，但右端边界项 $g(1)u_n(1) = g(1)$ 恒定不变！要让 $\vert g(1)\vert \le C \Vert u_n\Vert_p \to 0$ 成立，唯一可能是 **$g(1) = 0$**。

综合以上两步，微分算子 $T$ 的对偶算子为：

$$
(T^* g)(x) = -g'(x), \qquad D(T^*) = \big\{ g \in W^{1,q}(0, 1) : g(1) = 0 \big\}
$$

反过来，任何满足 $g(1)=0$ 的 $g\in W^{1,q}$ 都使边界项消失，从而满足对偶定义中的范数估计。右端点条件来自原定义域允许 $u(1)$ 自由变化。

1. **原算子互逆**：微积分基本定理表明，积分算子 $(T_{\mathrm{int}} u)(x) = \int_0^x u(t)\,dt$ 恰好是微分算子 $T_{\mathrm{diff}} u = u'$（带边界条件 $u(0) = 0$）的**精确逆算子**。
2. **对偶算子依然互逆**：检验我们求出的两个对偶算子 $T_{\mathrm{int}}^* g(x) = \int_x^1 g(t)\,dt$ 与 $T_{\mathrm{diff}}^* g(x) = -g'(x)$（带边界条件 $g(1) = 0$）：
   - 边界条件自动满足：$\left.\int_x^1 g(t)\,dt\right\vert_{x=1} = 0$；
   - 微分还原：$T_{\mathrm{diff}}^* \big(T_{\mathrm{int}}^* g\big)(x) = -\frac{d}{dx}\left(\int_x^1 g(t)\,dt\right) = g(x)$。

反方向同样成立。对 $g\in D(T_{\mathrm{diff}}^*)$，有 $\int_x^1 -g'(t)\,dt=g(x)-g(1)=g(x)$。

| **算子类型** | **原算子表达式 Tu** | **原空间边界/结构** | **对偶算子表达式 T∗g** | **对偶空间边界/结构** | **核心转化工具** |
| --- | --- | --- | --- | --- | --- |
| **有限维矩阵** | $(Au)_i = \sum_j A_{ij} u_j$ | 下三角矩阵 $A_{ij} = 0$ ($j \gt i$) | $(A^T g)_i = \sum_j A_{ji} g_j$ | 上三角矩阵 $(A^T)_{ij} = 0$ ($j \lt i$) | 有限求和交换次序 |
| **Volterra 积分算子** | $(Tu)(x) = \displaystyle\int_0^x u(t)\,dt$ | 积分从左端 $0$ 累积到 $x$ | $(T^*g)(x) = \displaystyle\int_x^1 g(t)\,dt$ | 积分从 $x$ 累积到右端 $1$ | **Fubini 定理** |
| **一阶微分算子** | $(Tu)(x) = u'(x)$ | 左端点固定 $u(0) = 0$ | $(T^*g)(x) = -g'(x)$ | 多出**负号**，转移为右端点 $g(1) = 0$ | **分部积分公式** |

微分从被测函数转移到测试函数后，可以继续定义分布导数。[广义函数、Dirac 分布与弱导数](/posts/functional-analysis/distributions/)。关于典范嵌入与自反性的证明，可参见 [MIT 18.102 泛函分析讲义](https://math.mit.edu/~kehle/files/Introduction_to_functional_analysis_18_102.pdf)。
