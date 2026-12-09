---
title: "Algebraic Structures - 代数结构"
course_id: "discrete-mathematics"
course_title: "离散数学"
section: ""
status: "updating"
created_at: "2026-10-14T21:43:17+08:00"
updated_at: "2026-12-08T11:55:20+08:00"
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

<span class="course-math" data-tex="(\mathbb{Q},+,\times),(\mathbb{R},+,\times)" data-display="false"><code>(\mathbb{Q},+,\times),(\mathbb{R},+,\times)</code></span> 是域，而且叫 **无限域（Infinite field）**。
<span class="course-math" data-tex="(\mathbb{Z}_{p},+_{p},\times _{p})" data-display="false"><code>(\mathbb{Z}_{p},+_{p},\times _{p})</code></span> 叫做素数域（Prime field）。
**有限域（Finite Field）** 的元素个数是素数幂 <span class="course-math" data-tex="p^{m}" data-display="false"><code>p^{m}</code></span>，通常记作 <span class="course-math" data-tex="\mathbb{F}_{p^{m}}" data-display="false"><code>\mathbb{F}_{p^{m}}</code></span>。
{% endraw %}
