---
title: "Algebraic Structures - 代数结构"
course_id: "discrete-mathematics"
course_title: "离散数学"
section: ""
status: "completed"
created_at: "2026-10-14T21:43:17+08:00"
updated_at: "2027-01-01T16:35:35+08:00"
reference: false
order: 5
layout: "course"
permalink: "/courses/discrete-mathematics/algebraic-structures/"
course_page: true
doc_type: "note"
description: "离散数学 · Algebraic Structures - 代数结构"
excerpt: "离散数学 · Algebraic Structures - 代数结构"
---

{% raw %}

## 群（Group）
{: #section-1 }


**群（Group）**：一个集合 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span>，有 **一个** 二元运算 <span class="course-math" data-tex="*" data-display="false"><code>*</code></span>，符合以下四个条件：
- **封闭性（Closure）：** <span class="course-math" data-tex="a,b\in G\to a*b=c \in G" data-display="false"><code>a,b\in G\to a*b=c \in G</code></span>
- **结合律（Associativity）：** <span class="course-math" data-tex="(a*b)*c=a*(b*c)" data-display="false"><code>(a*b)*c=a*(b*c)</code></span>
- **单位元（Identity Element）：** 存在唯一的元素 <span class="course-math" data-tex="1_{e}" data-display="false"><code>1_{e}</code></span>，使得对任意 <span class="course-math" data-tex="a\in G" data-display="false"><code>a\in G</code></span>，有 <span class="course-math" data-tex="a*1_{e}=a" data-display="false"><code>a*1_{e}=a</code></span>
- **逆元（Inverse）：** 对任意 <span class="course-math" data-tex="a\in G" data-display="false"><code>a\in G</code></span>，都存在一个元素 <span class="course-math" data-tex="a^{-1}" data-display="false"><code>a^{-1}</code></span>，使得 <span class="course-math" data-tex="a*a^{-1}=1_{e}" data-display="false"><code>a*a^{-1}=1_{e}</code></span>

记作 <span class="course-math" data-tex="(G,*)" data-display="false"><code>(G,*)</code></span>。

例如，这些都是群：
- <span class="course-math" data-tex="(\mathbb{Z},+),(\mathbb{Q},+), (\mathbb{R},+),(\mathbb{M}_{n\times n},+),(\mathbb{Q}^{*},\times),(\mathbb{R}^{*},\times)" data-display="false"><code>(\mathbb{Z},+),(\mathbb{Q},+), (\mathbb{R},+),(\mathbb{M}_{n\times n},+),(\mathbb{Q}^{*},\times),(\mathbb{R}^{*},\times)</code></span>
- General Linear Group：所有可逆 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 阶矩阵的集合，在矩阵乘法上是群。

**阿贝尔群（Abelian Group）：** 若 <span class="course-math" data-tex="*" data-display="false"><code>*</code></span> 运算满足可交换性。


### 置换群（Permutation Group）
{: #section-2 }


令 <span class="course-math" data-tex="s_{n}= \langle 1,2, \dots,n \rangle" data-display="false"><code>s_{n}= \langle 1,2, \dots,n \rangle</code></span>，记 <span class="course-math" data-tex="P_{n}" data-display="false"><code>P_{n}</code></span> 为 <span class="course-math" data-tex="s_{n}" data-display="false"><code>s_{n}</code></span> 的所有排列组成的集合。
对 <span class="course-math" data-tex="\pi,\rho \in P_{n}" data-display="false"><code>\pi,\rho \in P_{n}</code></span>，定义一种运算 <span class="course-math" data-tex="\pi \circ \rho" data-display="false"><code>\pi \circ \rho</code></span>，就是用 <span class="course-math" data-tex="\pi" data-display="false"><code>\pi</code></span> 来重排 <span class="course-math" data-tex="\rho" data-display="false"><code>\rho</code></span>。
那么，<span class="course-math" data-tex="(P_{n},\circ)" data-display="false"><code>(P_{n},\circ)</code></span> 是一个群，我们称为置换群（Permutation Group）。
置换群不是阿贝尔群。

置换群与置换矩阵**一一对应**。所以这里的运算 <span class="course-math" data-tex="\circ" data-display="false"><code>\circ</code></span> 可以看成对应的置换矩阵的 **矩阵乘法**。


## 环（Ring）
{: #section-3 }


若 <span class="course-math" data-tex="(R,+)" data-display="false"><code>(R,+)</code></span> 是一个阿贝尔群，那么我们再定义一个运算 <span class="course-math" data-tex="\times" data-display="false"><code>\times</code></span>，使得：
- **封闭性（Closure）：** <span class="course-math" data-tex="R" data-display="false"><code>R</code></span> 对 <span class="course-math" data-tex="\times" data-display="false"><code>\times</code></span> 封闭。
- **结合律（Associativity）：** <span class="course-math" data-tex="(a\times b)\times c=a\times(b\times c)" data-display="false"><code>(a\times b)\times c=a\times(b\times c)</code></span>
- **分配律（Distributivity）：** <span class="course-math" data-tex="a\times(b+c)=a\times b+a\times c" data-display="false"><code>a\times(b+c)=a\times b+a\times c</code></span>，且 <span class="course-math" data-tex="(a+b)\times c=a\times c+b\times c" data-display="false"><code>(a+b)\times c=a\times c+b\times c</code></span>

那么我们说 <span class="course-math" data-tex="(R,+,\times)" data-display="false"><code>(R,+,\times)</code></span> 是一个环（Ring）。

**交换环（Commutative Ring）：** 若 <span class="course-math" data-tex="\times" data-display="false"><code>\times</code></span> 运算满足可交换性。

**整环（Integral Domain）：** 若一个**交换环**符合两个性质：
- **乘法单位元（Identity Element）：** <span class="course-math" data-tex="a\times1=1\times a=a" data-display="false"><code>a\times1=1\times a=a</code></span>
- **非零积（Nonzero Product）：** 若 <span class="course-math" data-tex="a\times b=0" data-display="false"><code>a\times b=0</code></span>，那么 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 或 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 必有一个是 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>。

例如 <span class="course-math" data-tex="(\mathbb{Z},+,\times)" data-display="false"><code>(\mathbb{Z},+,\times)</code></span> 就是整环。<span class="course-math" data-tex="(\mathbb{Z}_{m},+,\times)" data-display="false"><code>(\mathbb{Z}_{m},+,\times)</code></span> 是交换环；<span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 为素数时是整环，为合数时不是整环。


## 域（Field）
{: #section-4 }


若一个**整环**的乘法还满足任意非零元素**存在逆元**，那么说它是一个 **域（Field）**。
即一个集合 <span class="course-math" data-tex="\mathbb{F}" data-display="false"><code>\mathbb{F}</code></span>，有两种运算 <span class="course-math" data-tex="+" data-display="false"><code>+</code></span> 和 <span class="course-math" data-tex="\cdot" data-display="false"><code>\cdot</code></span>，以及零元和单位元 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span> 和 <span class="course-math" data-tex="1" data-display="false"><code>1</code></span>，使得
- <span class="course-math" data-tex="(\mathbb{F},+)" data-display="false"><code>(\mathbb{F},+)</code></span> 是一个阿贝尔群，单位元为 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>。
- <span class="course-math" data-tex="(\mathbb{F}^{*},\cdot)" data-display="false"><code>(\mathbb{F}^{*},\cdot)</code></span> 是一个阿贝尔群，单位元为 <span class="course-math" data-tex="1" data-display="false"><code>1</code></span>。
- <span class="course-math" data-tex="0\cdot a=a\cdot0=0\forall a\in \mathbb{F}" data-display="false"><code>0\cdot a=a\cdot0=0\forall a\in \mathbb{F}</code></span>。
- <span class="course-math" data-tex="a\cdot(b+c)=a\cdot b+a\cdot c" data-display="false"><code>a\cdot(b+c)=a\cdot b+a\cdot c</code></span>。

<span class="course-math" data-tex="(\mathbb{Q},+,\times),(\mathbb{R},+,\times)" data-display="false"><code>(\mathbb{Q},+,\times),(\mathbb{R},+,\times)</code></span> 是域，而且叫 **无限域（Infinite field）**。
<span class="course-math" data-tex="(\mathbb{Z}_{p},+_{p},\times _{p})" data-display="false"><code>(\mathbb{Z}_{p},+_{p},\times _{p})</code></span> 叫做素数域（Prime field）。

**有限域（Finite Field）**：若 <span class="course-math" data-tex="\mathbb{F}" data-display="false"><code>\mathbb{F}</code></span> 为有限集合。
- 素数域 <span class="course-math" data-tex="\mathbb{F}_{p}" data-display="false"><code>\mathbb{F}_{p}</code></span>：<span class="course-math" data-tex="\mathbb{Z}_{p}" data-display="false"><code>\mathbb{Z}_{p}</code></span> 配上模 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 意义的加法和乘法。

对于一个有限域 <span class="course-math" data-tex="\mathbb{F}" data-display="false"><code>\mathbb{F}</code></span>，定义 <span class="course-math" data-tex="S_{r}=1+1+ \dots + 1" data-display="false"><code>S_{r}=1+1+ \dots + 1</code></span>（<span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 个 <span class="course-math" data-tex="1" data-display="false"><code>1</code></span>）。
- 必然会存在一个 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 使得 <span class="course-math" data-tex="S_{r}=0" data-display="false"><code>S_{r}=0</code></span>，否则就和有限性矛盾了。
- 令 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 为最小的使得 <span class="course-math" data-tex="S_{p}=0" data-display="false"><code>S_{p}=0</code></span> 的正整数。<span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 一定是一个质数！
- 若 <span class="course-math" data-tex="p=a\cdot b" data-display="false"><code>p=a\cdot b</code></span>，其中 <span class="course-math" data-tex="0&lt;a,b&lt;p" data-display="false"><code>0&lt;a,b&lt;p</code></span>，那么由分配律，<span class="course-math" data-tex="0=S_{p}=S_{a}\cdot S_{b}" data-display="false"><code>0=S_{p}=S_{a}\cdot S_{b}</code></span>，那么 <span class="course-math" data-tex="S_{a}" data-display="false"><code>S_{a}</code></span> 或 <span class="course-math" data-tex="S_{b}" data-display="false"><code>S_{b}</code></span> 肯定有一个是 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>，与 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 最小矛盾！
- 把 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 叫做 <span class="course-math" data-tex="\mathbb{F}" data-display="false"><code>\mathbb{F}</code></span> 的 characteristic。
- 子集 <span class="course-math" data-tex="\{ 0,S_{1},S_{2}, \dots, S_{p-1} \} \subseteq \mathbb{F}" data-display="false"><code>\{ 0,S_{1},S_{2}, \dots, S_{p-1} \} \subseteq \mathbb{F}</code></span>，是同构于（isomorphic）<span class="course-math" data-tex="\mathbb{F}_{p}" data-display="false"><code>\mathbb{F}_{p}</code></span> 的。

有限域的元素个数都是素数幂 <span class="course-math" data-tex="p^{m}" data-display="false"><code>p^{m}</code></span> 个，记为
<span class="course-math course-math-display" data-tex="\mathbb{F}_{p^{m}}\cong \mathbb{F}_{p}^{m}" data-display="true"><code>\mathbb{F}_{p^{m}}\cong \mathbb{F}_{p}^{m}</code></span>
也就是说同构为一个素数域 <span class="course-math" data-tex="\mathbb{F}_{p}" data-display="false"><code>\mathbb{F}_{p}</code></span> 上的 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 维向量空间。

唯一性：对于任意的素数幂 <span class="course-math" data-tex="q" data-display="false"><code>q</code></span>，只有唯一的 <span class="course-math" data-tex="q" data-display="false"><code>q</code></span> 阶有限域。任何同阶的有限域都是本质相同的。
Binary Field - characteristic-2 有限域 <span class="course-math" data-tex="\mathbb{F}_{2^{m}}" data-display="false"><code>\mathbb{F}_{2^{m}}</code></span>
- 元素定义为 <span class="course-math" data-tex="\mathbb{F}_{2}" data-display="false"><code>\mathbb{F}_{2}</code></span> 上度数 <span class="course-math" data-tex="\leq m-1" data-display="false"><code>\leq m-1</code></span> 的多项式。
- <span class="course-math" data-tex="\mathbb{F}_{2^m} := \{a_{m-1}x^{m-1} + a_{m-2}x^{m-2} + \cdots + a_2x^2 + a_1x + a_0 : a_i \in \mathbb{F}_2\}" data-display="false"><code>\mathbb{F}_{2^m} := \{a_{m-1}x^{m-1} + a_{m-2}x^{m-2} + \cdots + a_2x^2 + a_1x + a_0 : a_i \in \mathbb{F}_2\}</code></span>
- 定义一个 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 次的不可约（irreducible polynomial）多项式 <span class="course-math" data-tex="f(x)" data-display="false"><code>f(x)</code></span>，于是域上的乘法就是模 <span class="course-math" data-tex="f(x)" data-display="false"><code>f(x)</code></span>。
- 例如在 <span class="course-math" data-tex="\mathbb{F}_{2}" data-display="false"><code>\mathbb{F}_{2}</code></span> 上，<span class="course-math" data-tex="f(x)=x^{4}+1=(x+1)^{4}" data-display="false"><code>f(x)=x^{4}+1=(x+1)^{4}</code></span> 是可约的，<span class="course-math" data-tex="f(x)=x^{4}+x^{2}+1=(x^{2}+x+1)^{2}" data-display="false"><code>f(x)=x^{4}+x^{2}+1=(x^{2}+x+1)^{2}</code></span> 是可约的。不过 <span class="course-math" data-tex="f(x)=x^{4}+x+1" data-display="false"><code>f(x)=x^{4}+x+1</code></span> 是不可约的。
- 一方面，<span class="course-math" data-tex="\mathbb{F}_{2^{4}}" data-display="false"><code>\mathbb{F}_{2^{4}}</code></span> 可以表示成所有 <span class="course-math" data-tex="\mathbb{F}_{2}" data-display="false"><code>\mathbb{F}_{2}</code></span> 上的度数 <span class="course-math" data-tex="\leq3" data-display="false"><code>\leq3</code></span> 的多项式：

|       |           |           |               |
| ----- | --------- | --------- | ------------- |
| <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>   | <span class="course-math" data-tex="z^2" data-display="false"><code>z^2</code></span>     | <span class="course-math" data-tex="z^3" data-display="false"><code>z^3</code></span>     | <span class="course-math" data-tex="z^3+z^2" data-display="false"><code>z^3+z^2</code></span>     |
| <span class="course-math" data-tex="1" data-display="false"><code>1</code></span>   | <span class="course-math" data-tex="z^2+1" data-display="false"><code>z^2+1</code></span>   | <span class="course-math" data-tex="z^3+1" data-display="false"><code>z^3+1</code></span>   | <span class="course-math" data-tex="z^3+z^2+1" data-display="false"><code>z^3+z^2+1</code></span>   |
| <span class="course-math" data-tex="z" data-display="false"><code>z</code></span>   | <span class="course-math" data-tex="z^2+z" data-display="false"><code>z^2+z</code></span>   | <span class="course-math" data-tex="z^3+z" data-display="false"><code>z^3+z</code></span>   | <span class="course-math" data-tex="z^3+z^2+z" data-display="false"><code>z^3+z^2+z</code></span>   |
| <span class="course-math" data-tex="z+1" data-display="false"><code>z+1</code></span> | <span class="course-math" data-tex="z^2+z+1" data-display="false"><code>z^2+z+1</code></span> | <span class="course-math" data-tex="z^3+z+1" data-display="false"><code>z^3+z+1</code></span> | <span class="course-math" data-tex="z^3+z^2+z+1" data-display="false"><code>z^3+z^2+z+1</code></span> |

- 另一方面，可以找一组基。令 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 是 <span class="course-math" data-tex="f(x)=x^{4}+x+1" data-display="false"><code>f(x)=x^{4}+x+1</code></span> 的一个根，那么它是一个生成元，<span class="course-math" data-tex="\mathbb{F}_{2^{4}}" data-display="false"><code>\mathbb{F}_{2^{4}}</code></span> 可以表示成：

<span class="course-math course-math-display" data-tex="\begin{array}{lll}&#10;\alpha^0 = 1 &amp; \alpha^1 = \alpha &amp; \alpha^2 \\&#10;\alpha^3 &amp; \alpha^4 = \alpha + 1 &amp; \alpha^5 = \alpha^2 + \alpha \\&#10;\alpha^6 = \alpha^3 + \alpha^2 &amp; \alpha^7 = \alpha^3 + \alpha + 1 &amp; \alpha^8 = \alpha^2 + 1 \\&#10;\alpha^9 = \alpha^3 + \alpha &amp; \alpha^{10} = \alpha^2 + \alpha + 1 &amp; \alpha^{11} = \alpha^3 + \alpha^2 + \alpha \\&#10;\alpha^{12} = \alpha^3 + \alpha^2 + \alpha + 1 &amp; \alpha^{13} = \alpha^3 + \alpha^2 + 1 &amp; \alpha^{14} = \alpha^3 + 1 \\&#10;\alpha^{15} = 1&#10;\end{array}" data-display="true"><code>\begin{array}{lll}&#10;\alpha^0 = 1 &amp; \alpha^1 = \alpha &amp; \alpha^2 \\&#10;\alpha^3 &amp; \alpha^4 = \alpha + 1 &amp; \alpha^5 = \alpha^2 + \alpha \\&#10;\alpha^6 = \alpha^3 + \alpha^2 &amp; \alpha^7 = \alpha^3 + \alpha + 1 &amp; \alpha^8 = \alpha^2 + 1 \\&#10;\alpha^9 = \alpha^3 + \alpha &amp; \alpha^{10} = \alpha^2 + \alpha + 1 &amp; \alpha^{11} = \alpha^3 + \alpha^2 + \alpha \\&#10;\alpha^{12} = \alpha^3 + \alpha^2 + \alpha + 1 &amp; \alpha^{13} = \alpha^3 + \alpha^2 + 1 &amp; \alpha^{14} = \alpha^3 + 1 \\&#10;\alpha^{15} = 1&#10;\end{array}</code></span>
- 这里 <span class="course-math" data-tex="\langle \alpha ^{3},\alpha ^{2},\alpha, 1 \rangle" data-display="false"><code>\langle \alpha ^{3},\alpha ^{2},\alpha, 1 \rangle</code></span> 就是一组 <span class="course-math" data-tex="\mathbb{F}_{2^{4}}" data-display="false"><code>\mathbb{F}_{2^{4}}</code></span> 的基。

Let <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> be a prime and <span class="course-math" data-tex="m \geq 2" data-display="false"><code>m \geq 2</code></span>. Let <span class="course-math" data-tex="\mathbb{F}_p[z]" data-display="false"><code>\mathbb{F}_p[z]</code></span> denote the set of all polynomials in the variable <span class="course-math" data-tex="z" data-display="false"><code>z</code></span> with coefficients from <span class="course-math" data-tex="\mathbb{F}_p" data-display="false"><code>\mathbb{F}_p</code></span>. Let <span class="course-math" data-tex="f(z)" data-display="false"><code>f(z)</code></span> be an *irreducible polynomial of degree <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> in <span class="course-math" data-tex="\mathbb{F}_p[z]" data-display="false"><code>\mathbb{F}_p[z]</code></span>*.
The elements of <span class="course-math" data-tex="\mathbb{F}_{p^m}" data-display="false"><code>\mathbb{F}_{p^m}</code></span> are the polynomials in <span class="course-math" data-tex="\mathbb{F}_p[z]" data-display="false"><code>\mathbb{F}_p[z]</code></span> of degree <span class="course-math" data-tex="\leq m - 1" data-display="false"><code>\leq m - 1</code></span>:
<span class="course-math course-math-display" data-tex="\mathbb{F}_{p^m} = \{a_{m-1}z^{m-1} + a_{m-2}z^{m-2} + \cdots + a_2z^2 + a_1z + a_0 : a_i \in \mathbb{F}_p\}." data-display="true"><code>\mathbb{F}_{p^m} = \{a_{m-1}z^{m-1} + a_{m-2}z^{m-2} + \cdots + a_2z^2 + a_1z + a_0 : a_i \in \mathbb{F}_p\}.</code></span>
- *Addition*: usual addition of polynomials, with coefficients arithmetic performed in <span class="course-math" data-tex="\mathbb{F}_p" data-display="false"><code>\mathbb{F}_p</code></span>.
- *Multiplication*: performed modulo the polynomial <span class="course-math" data-tex="f(z)" data-display="false"><code>f(z)</code></span>.

- A finite field <span class="course-math" data-tex="\mathbb{F}_{p^m}" data-display="false"><code>\mathbb{F}_{p^m}</code></span> has precisely one subfield of order <span class="course-math" data-tex="p^\ell" data-display="false"><code>p^\ell</code></span> for each positive divisor <span class="course-math" data-tex="\ell" data-display="false"><code>\ell</code></span> of <span class="course-math" data-tex="m" data-display="false"><code>m</code></span>.

The elements of this subfield are the elements <span class="course-math" data-tex="a \in \mathbb{F}_{p^m}" data-display="false"><code>a \in \mathbb{F}_{p^m}</code></span> satisfying <span class="course-math" data-tex="a^{p^\ell} = a" data-display="false"><code>a^{p^\ell} = a</code></span>; Conversely, every subfield of <span class="course-math" data-tex="\mathbb{F}_{p^m}" data-display="false"><code>\mathbb{F}_{p^m}</code></span> has order <span class="course-math" data-tex="p^\ell" data-display="false"><code>p^\ell</code></span> for some positive divisor <span class="course-math" data-tex="\ell" data-display="false"><code>\ell</code></span> of <span class="course-math" data-tex="m" data-display="false"><code>m</code></span>.
{% endraw %}
