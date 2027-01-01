---
title: "Algorithm - 算法"
course_id: "discrete-mathematics"
course_title: "离散数学"
section: ""
status: "completed"
created_at: "2026-09-30T19:28:05+08:00"
updated_at: "2027-01-01T16:36:19+08:00"
reference: false
order: 3
layout: "course"
permalink: "/courses/discrete-mathematics/algorithm/"
course_page: true
doc_type: "note"
description: "离散数学 · Algorithm - 算法"
excerpt: "离散数学 · Algorithm - 算法"
---

{% raw %}

算法：解决问题或用于计算的，有限序列的精确指令。

>  Algorithm 出自“Algoritmi”，这是花拉子米（al-Khwārizmī）的拉丁文译名。

我们关心随着 input size（记作 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span>）变大，运行时间的渐进表现（Asymptotic behavior）。使用大 <span class="course-math" data-tex="O" data-display="false"><code>O</code></span> 记号表示上界：<span class="course-math" data-tex="f(n)=O(g(n))" data-display="false"><code>f(n)=O(g(n))</code></span> 若
<span class="course-math course-math-display" data-tex="\exists c&gt;0,n_0,\ \forall n&gt;n_0 , \lvert f(n) \rvert\leq c \lvert g(n) \rvert" data-display="true"><code>\exists c&gt;0,n_0,\ \forall n&gt;n_0 , \lvert f(n) \rvert\leq c \lvert g(n) \rvert</code></span>
结论：<span class="course-math" data-tex="f(x)=\sum_{i=0}^{n} a_{i}x^{i}=O(x^{n})" data-display="false"><code>f(x)=\sum_{i=0}^{n} a_{i}x^{i}=O(x^{n})</code></span>。（多项式的主项决定增长速度）
- <span class="course-math" data-tex="1+2+\cdots+n=O(n^{2})" data-display="false"><code>1+2+\cdots+n=O(n^{2})</code></span>
- <span class="course-math" data-tex="n!=O(n^{n})" data-display="false"><code>n!=O(n^{n})</code></span>
- <span class="course-math" data-tex="\log n!=O(n\log n)" data-display="false"><code>\log n!=O(n\log n)</code></span>
- <span class="course-math" data-tex="\log_{a}n=O(n)" data-display="false"><code>\log_{a}n=O(n)</code></span>，<span class="course-math" data-tex="a\geq 2" data-display="false"><code>a\geq 2</code></span> 为整数
- <span class="course-math" data-tex="n^{a}=O(n^{b})" data-display="false"><code>n^{a}=O(n^{b})</code></span>，<span class="course-math" data-tex="a\leq b" data-display="false"><code>a\leq b</code></span> 为整数
- <span class="course-math" data-tex="n^{a}=O(2^{n})" data-display="false"><code>n^{a}=O(2^{n})</code></span>，<span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 为整数
- <span class="course-math" data-tex="n^{n}" data-display="false"><code>n^{n}</code></span> 并不是 <span class="course-math" data-tex="O(n!)" data-display="false"><code>O(n!)</code></span> 的。
- 但是，<span class="course-math" data-tex="n\log n=O(\log n!)" data-display="false"><code>n\log n=O(\log n!)</code></span>。
- 这是因为，<span class="course-math" data-tex="n^{n}\leq(n!)^{2}" data-display="false"><code>n^{n}\leq(n!)^{2}</code></span>。

定理：若 <span class="course-math" data-tex="f_{1}(x)=O(g_{1}(x)),f_{2}(x)=O(g_{2}(x))" data-display="false"><code>f_{1}(x)=O(g_{1}(x)),f_{2}(x)=O(g_{2}(x))</code></span>，则
- <span class="course-math" data-tex="(f_{1}+f_{2})(x)=O(\max(\lvert g_{1}(x)\rvert ,\lvert g_{2}(x)\rvert ))" data-display="false"><code>(f_{1}+f_{2})(x)=O(\max(\lvert g_{1}(x)\rvert ,\lvert g_{2}(x)\rvert ))</code></span>
- <span class="course-math" data-tex="(f_{1}f_{2})(x)=O(g_{1}(x)g_{2}(x))" data-display="false"><code>(f_{1}f_{2})(x)=O(g_{1}(x)g_{2}(x))</code></span>

类似于大 <span class="course-math" data-tex="O" data-display="false"><code>O</code></span> 记号，还有表示下界的 <span class="course-math" data-tex="\Omega" data-display="false"><code>\Omega</code></span> 记号，还有表示渐进同阶的 <span class="course-math" data-tex="\Theta" data-display="false"><code>\Theta</code></span> 记号。

计算问题（Computational Problem）：定义了输入和输出。
实例（Instance）：一个问题的实例是一组问题所需的所有输入。
正确的算法（Correct Algorithm）：对所有的输入实例都能给出正确的解答。

时间复杂度（Time complexity）：基础的机器运算（Machine Operations）的数量。
空间复杂度（Space complexity）：需要的内存量（Amount of memory）。
复杂度实际上是 input size 的函数。
**定义 input size：** 能够编码输入数据所需要的最少的比特数。
- 例如，输入数据是一个整数 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span>，则 input size 就是 <span class="course-math" data-tex="\log_{2}n" data-display="false"><code>\log_{2}n</code></span>。也就是说，朴素的判断合数的算法（试除法）的复杂度实际上是 <span class="course-math" data-tex="O(2^{\text{size}(n)})" data-display="false"><code>O(2^{\text{size}(n)})</code></span>。
- 例如，输入数据是一个数组 <span class="course-math" data-tex="a_{1},a_{2},\dots,a_{n}" data-display="false"><code>a_{1},a_{2},\dots,a_{n}</code></span>，则 input size 约为 <span class="course-math" data-tex="n\cdot\log_{2}a" data-display="false"><code>n\cdot\log_{2}a</code></span>，其中 <span class="course-math" data-tex="a=\max a_i" data-display="false"><code>a=\max a_i</code></span>。元素位宽固定时，表示复杂度只需考虑元素个数 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span>。
- 例如要计算 <span class="course-math" data-tex="a\times b" data-display="false"><code>a\times b</code></span>，可以定义 <span class="course-math" data-tex="t=\log_{2}\max(a,b)" data-display="false"><code>t=\log_{2}\max(a,b)</code></span>。

**定义** 正函数 <span class="course-math" data-tex="f(n)" data-display="false"><code>f(n)</code></span> 和 <span class="course-math" data-tex="g(n)" data-display="false"><code>g(n)</code></span> 是同类的（of the **same type**），若
<span class="course-math course-math-display" data-tex="c_{1}g(n^{a_{1}})^{b_{1}}\leq f(n)\leq c_{2}g(n^{a_{2}})^{b_{2}}" data-display="true"><code>c_{1}g(n^{a_{1}})^{b_{1}}\leq f(n)\leq c_{2}g(n^{a_{2}})^{b_{2}}</code></span>
对所有足够大的 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span>。其中 <span class="course-math" data-tex="a_{1},a_{2},b_{1},b_{2},c_{1},c_{2}" data-display="false"><code>a_{1},a_{2},b_{1},b_{2},c_{1},c_{2}</code></span> 为正常数。


## P, NP, NPC
{: #section-1 }


对于 **判定性问题（Decision Problems）**，我们对于一个输入数据，最终输出 yes / no 两种结果。若问题为 <span class="course-math" data-tex="L" data-display="false"><code>L</code></span>，输入为 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span>，我们可以记 <span class="course-math" data-tex="x\in L" data-display="false"><code>x\in L</code></span> 表示结果为 yes，记 <span class="course-math" data-tex="x\notin L" data-display="false"><code>x\notin L</code></span> 表示结果为 no。
- 另外还有 **优化问题（Optimization problem）**，要找到一种最优的答案。一般来说，优化问题会有其对应的判定性问题。

例如：背包问题及其判定性版本（Knapsack vs. DKnapsack）。
- 这里的优化问题：找到最大的 <span class="course-math" data-tex="\sum _{i \in T}v_{i}" data-display="false"><code>\sum _{i \in T}v_{i}</code></span> 使得 <span class="course-math" data-tex="\sum _{i \in T}w_{i}\leq{}W" data-display="false"><code>\sum _{i \in T}w_{i}\leq{}W</code></span>。
- 这里的判定性问题：给定 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span>，是否存在一个背包中元素的子集 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span>，使得总重量不超过容量 <span class="course-math" data-tex="W" data-display="false"><code>W</code></span>，且总价值至少是 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span>？
- 我们只要解决了优化问题，就可以解决这里的判定性问题（比较 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 与优化的答案即可）。

一般来说，对于互相对应的问题，难度：**Decision Problem <span class="course-math" data-tex="\leq{}" data-display="false"><code>\leq{}</code></span> Optimization Problem**。也就是说，只要能解决优化问题，对应的判定性问题就显然可以解决。**如果我们知道判定性问题是难的，那我们就会知道对应的优化问题也难。** 因此，对判定性问题分类很有意义。

**定义** 一个算法是 **polynomial-time**，若其运行时间是 <span class="course-math" data-tex="O(n^{k})" data-display="false"><code>O(n^{k})</code></span> 的。这里 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 是与 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 无关的常数，而 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 是问题的 **input size**。
**定义** 一个算法是 **nonpolynomial-time**，若其运行时间不是 <span class="course-math" data-tex="O(n^{k})" data-display="false"><code>O(n^{k})</code></span> 的，对任意 <span class="course-math" data-tex="k\geq{}0" data-display="false"><code>k\geq{}0</code></span>。


### Class P
{: #section-2 }


**Class P** 包含了所有能在 polynomial time 解决的判定性问题。（也就是说，存在一个 polynomial-time 的算法能判定问题的 yes / no）

证明一个判定性问题在 Class P 里面，只需要找到一个 问题的 polynomial-time 算法。而证明不在这个 Class P 里面，就难得多。


### Class NP
{: #section-3 }


**定义** **证书（Certificate）**：一个对应 yes-input 的特定对象，可以用来证明这个 input 确实是 yes-input。

**Class NP** 包含了所有这样的判定性问题：对于每个 yes-input，都存在一个证书，使得我们可以在 polynomial time 里验证这个输入确实是一个 yes-input。

NP 是 nondeterministic polynomial-time。（另一种定义：能在 nondeterministic Turing machine 上多项式时间解决）。

我们有：
<span class="course-math course-math-display" data-tex="\mathrm{P}\subseteq \mathrm{NP}" data-display="true"><code>\mathrm{P}\subseteq \mathrm{NP}</code></span>
而 P 与 NP 是否相等还是悬而未决的。

例：判定合数。这个问题属于 NP。
- 这里的 yes-input 就是合数。
- 证书：一个整数 <span class="course-math" data-tex="a(1&lt;a&lt;n)" data-display="false"><code>a(1&lt;a&lt;n)</code></span>，使得 <span class="course-math" data-tex="a\mid n" data-display="false"><code>a\mid n</code></span>。
- 给定一个 yes-input，我们用这个证书（整数 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span>）可以在 <span class="course-math" data-tex="O((\log _{2}n)^{2})" data-display="false"><code>O((\log _{2}n)^{2})</code></span> 内检查它确实是 yes-input。因此它是属于 NP 的。

DKnapsack 也属于 NP。验证一个子集，只需要求和即可。


### 归约（Reduction）
{: #section-4 }


归约（reduction）是问题之间的关系。问题 Q 可以被归约为问题 Q'，若任意问题 Q 的实例都可以被重写为 Q' 的实例。

**例如，** Q：乘两个正数，Q'：加两个数，那么 Q 可以被归约为 Q'，通过一个对数变换：
<span class="course-math course-math-display" data-tex="xy=\exp(\log x+\log y)" data-display="true"><code>xy=\exp(\log x+\log y)</code></span>

**多项式时间归约（Polynomial-Time Reduction）**：设有问题 <span class="course-math" data-tex="L_{1},L_{2}" data-display="false"><code>L_{1},L_{2}</code></span>，那么 <span class="course-math" data-tex="L_{1}" data-display="false"><code>L_{1}</code></span> 到 <span class="course-math" data-tex="L_{2}" data-display="false"><code>L_{2}</code></span> 的一个多项式时间归约，是一个可在多项式时间内计算的变换 <span class="course-math" data-tex="f" data-display="false"><code>f</code></span>，使得 <span class="course-math" data-tex="f" data-display="false"><code>f</code></span> 把 <span class="course-math" data-tex="L_{1}" data-display="false"><code>L_{1}</code></span> 的任一 yes-input 映射到 <span class="course-math" data-tex="L_{2}" data-display="false"><code>L_{2}</code></span> 的一个 yes-input，把 <span class="course-math" data-tex="L_{1}" data-display="false"><code>L_{1}</code></span> 的任一 no-input 映射到 <span class="course-math" data-tex="L_{2}" data-display="false"><code>L_{2}</code></span> 的一个 no-input。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Algorithm%20-%20%E7%AE%97%E6%B3%95-1.webp' | relative_url }}{% raw %}" alt="Algorithm - 算法-1" width="413" height="207" loading="lazy" decoding="async">
记作：
<span class="course-math course-math-display" data-tex="L_{1}\leq_{{P}}L_{2}" data-display="true"><code>L_{1}\leq_{{P}}L_{2}</code></span>
直观来说这代表 <span class="course-math" data-tex="L_{1}" data-display="false"><code>L_{1}</code></span> 不难于 <span class="course-math" data-tex="L_{2}" data-display="false"><code>L_{2}</code></span>。这是因为，有了 <span class="course-math" data-tex="L_{2}" data-display="false"><code>L_{2}</code></span> 的算法，就能得到 <span class="course-math" data-tex="L_{1}" data-display="false"><code>L_{1}</code></span> 的算法：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Algorithm%20-%20%E7%AE%97%E6%B3%95-2.webp' | relative_url }}{% raw %}" alt="Algorithm - 算法-2" width="513" height="118" loading="lazy" decoding="async">
如果 <span class="course-math" data-tex="A_{2}" data-display="false"><code>A_{2}</code></span> 是多项式时间的，那么 <span class="course-math" data-tex="A_{1}" data-display="false"><code>A_{1}</code></span> 也是多项式时间的。这就推出了下面的定理：

**如果 <span class="course-math" data-tex="L_{1}\leq _{P}L_{2}" data-display="false"><code>L_{1}\leq _{P}L_{2}</code></span>，且 <span class="course-math" data-tex="L_{2}\in \mathrm{P}" data-display="false"><code>L_{2}\in \mathrm{P}</code></span>，那么 <span class="course-math" data-tex="L_{1}\in \mathrm{P}" data-display="false"><code>L_{1}\in \mathrm{P}</code></span>**。

归约有传递性：若 <span class="course-math" data-tex="L_{1}\leq _{P} L_{2}" data-display="false"><code>L_{1}\leq _{P} L_{2}</code></span> 且 <span class="course-math" data-tex="L_{2}\leq_P L_{3}" data-display="false"><code>L_{2}\leq_P L_{3}</code></span>，那么 <span class="course-math" data-tex="L_{1} \leq_P L_{3}" data-display="false"><code>L_{1} \leq_P L_{3}</code></span>。（把两个归约的函数复合一下）


### Class NP-Complete (NPC)
{: #section-5 }


**Class NPC** 包含了所有符合下列条件的问题 <span class="course-math" data-tex="L" data-display="false"><code>L</code></span>：
- <span class="course-math" data-tex="L\in \mathrm{NP}" data-display="false"><code>L\in \mathrm{NP}</code></span>
- <span class="course-math" data-tex="\forall L&#x27; \in \mathrm{NP}, L&#x27;\leq _{P}L" data-display="false"><code>\forall L&#x27; \in \mathrm{NP}, L&#x27;\leq _{P}L</code></span>

直观来说这代表 NPC 中包含了 NP 中最难的问题。

定理：对某个 <span class="course-math" data-tex="L\in\text{NPC}" data-display="false"><code>L\in\text{NPC}</code></span>：
- 若 <span class="course-math" data-tex="L \in \mathrm{P}" data-display="false"><code>L \in \mathrm{P}</code></span>，则 <span class="course-math" data-tex="\mathrm{NP}=\mathrm{P}" data-display="false"><code>\mathrm{NP}=\mathrm{P}</code></span>。
- 若 <span class="course-math" data-tex="L \notin \mathrm{P}" data-display="false"><code>L \notin \mathrm{P}</code></span>，则 <span class="course-math" data-tex="\mathrm{NP}\neq{}\mathrm{P}" data-display="false"><code>\mathrm{NP}\neq{}\mathrm{P}</code></span>。且所有 NPC 里的问题也都不属于 P。

那么，要么所有 NPC 问题都在多项式时间内可解，要么所有 NPC 问题都在多项式时间内不可解。

假如 <span class="course-math" data-tex="\mathrm{P}\neq{}\mathrm{NP}" data-display="false"><code>\mathrm{P}\neq{}\mathrm{NP}</code></span>，那么可以画这样一个集合关系图：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Algorithm%20-%20%E7%AE%97%E6%B3%95-3.webp' | relative_url }}{% raw %}" alt="Algorithm - 算法-3" width="351" height="352" loading="lazy" decoding="async">


### 近似算法（Approximation Algorithm）
{: #section-6 }


对于 NP 问题，有时可以在较快的时间内找到一个近似解。


### SAT 问题
{: #section-7 }


可满足性问题（Satisfiable / SAT Problem）：是否存在一组赋值，能使得一个布尔表达式为真。
- CNF（Conjunctive Normal Form, 括号之间是 <span class="course-math" data-tex="\land" data-display="false"><code>\land</code></span>） / DNF（Disjunctive Normal Form, 括号之间是 <span class="course-math" data-tex="\lor" data-display="false"><code>\lor</code></span>）
- 2-CNF：括号里面是两个 literal。例如 <span class="course-math" data-tex="(x\lor y)\land(\neg x\lor y)\land(x\lor \neg y)" data-display="false"><code>(x\lor y)\land(\neg x\lor y)\land(x\lor \neg y)</code></span>.
- k-CNF：<span class="course-math" data-tex="f_{1}\land f_{2}\land \dots \land f_{n}" data-display="false"><code>f_{1}\land f_{2}\land \dots \land f_{n}</code></span>，其中 <span class="course-math" data-tex="f_i = y_{i,1} \lor y_{i,2} \lor \cdots \lor y_{i,k}" data-display="false"><code>f_i = y_{i,1} \lor y_{i,2} \lor \cdots \lor y_{i,k}</code></span>。

kSAT：判定一个 k-CNF 是否是可满足的。
2SAT 属于 P。图论建模：建立一个图，每个顶点表示一个 literal（变量或变量的否定），且
<span class="course-math course-math-display" data-tex="(x,y)\in E \leftrightarrow \exists \text{ a clause }(\neg x\lor y)" data-display="true"><code>(x,y)\in E \leftrightarrow \exists \text{ a clause }(\neg x\lor y)</code></span>
注意到，如果有边 <span class="course-math" data-tex="(x,y)" data-display="false"><code>(x,y)</code></span>，那么就会有边 <span class="course-math" data-tex="(\neg y,\neg x)" data-display="false"><code>(\neg y,\neg x)</code></span>。
**定理。** 一个 2-CNF <span class="course-math" data-tex="f" data-display="false"><code>f</code></span> 是不可满足的，当且仅当存在一个变量 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 使得，存在一条从 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 到 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 的路径且存在一条从 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 到 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 的路径。证明：
- “当”：存在路径 <span class="course-math" data-tex="p_{1}:x\to\dots\to \neg x" data-display="false"><code>p_{1}:x\to\dots\to \neg x</code></span>，<span class="course-math" data-tex="p_{2}:\neg x\to\dots\to x" data-display="false"><code>p_{2}:\neg x\to\dots\to x</code></span>。对于任意赋值 <span class="course-math" data-tex="\rho" data-display="false"><code>\rho</code></span>，若 <span class="course-math" data-tex="\rho(x)=T" data-display="false"><code>\rho(x)=T</code></span>，那么 <span class="course-math" data-tex="p_{1}" data-display="false"><code>p_{1}</code></span> 上就存在一条边 <span class="course-math" data-tex="(\alpha, \beta)" data-display="false"><code>(\alpha, \beta)</code></span> 使得 <span class="course-math" data-tex="\rho(\alpha)=T,\rho(\beta)=F" data-display="false"><code>\rho(\alpha)=T,\rho(\beta)=F</code></span>，于是 clause <span class="course-math" data-tex="(\neg \alpha \lor \beta)" data-display="false"><code>(\neg \alpha \lor \beta)</code></span> 就为 <span class="course-math" data-tex="F" data-display="false"><code>F</code></span>，于是不可满足。若 <span class="course-math" data-tex="\rho(x)=F" data-display="false"><code>\rho(x)=F</code></span>，那么 <span class="course-math" data-tex="p_{2}" data-display="false"><code>p_{2}</code></span> 上就存在这样的边，于是也不可满足。
- “仅当”：通过逆否命题证明。如果不存在这样的路径，那么存在这样的算法来找到一组满足 <span class="course-math" data-tex="f" data-display="false"><code>f</code></span> 的赋值：不断找到还没有赋值的 literal <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>，如果没有从 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 到 <span class="course-math" data-tex="\neg \alpha" data-display="false"><code>\neg \alpha</code></span> 的路径，就从 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 出发，把所有可到达的顶点都设为 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span>，把对应的 negation 设为 false。
- 这样的算法是良定义的，因为不会同时存在从 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 到 <span class="course-math" data-tex="y" data-display="false"><code>y</code></span> 与 <span class="course-math" data-tex="\neg y" data-display="false"><code>\neg y</code></span> 的路径。若同时存在，那么就存在 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 到 <span class="course-math" data-tex="\neg y" data-display="false"><code>\neg y</code></span> 与 <span class="course-math" data-tex="\neg y" data-display="false"><code>\neg y</code></span> 到 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 的路径，于是有 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 到 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 的路径，矛盾！

这个定理也就相当于：可满足等价于对于任意变量 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span>，从 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 到 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 的路径和从 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 到 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 的路径不同时存在。
于是这个判定问题也就相当于对于每个变量去判定是否同时存在 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 到 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 和 <span class="course-math" data-tex="\neg x" data-display="false"><code>\neg x</code></span> 到 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 的路径。这些判定都是多项式时间内可以完成的。故 2SAT 属于 P。

Cook's Theorem：
<span class="course-math course-math-display" data-tex="\mathrm{SAT} \in \mathrm{NPC}" data-display="true"><code>\mathrm{SAT} \in \mathrm{NPC}</code></span>
特别的，<span class="course-math" data-tex="3\mathrm{SAT}\in \mathrm{NPC}" data-display="false"><code>3\mathrm{SAT}\in \mathrm{NPC}</code></span>。我们会用这个来证明一些问题是 NPC 的：只需证明一个问题属于 NP，且 3SAT 可以归约到它。


### DCLIQUE 问题
{: #section-8 }


clique：<span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 的一个完全子图。
CLIQUE 问题：找到一个图的最大的 clique。
DCLIQUE 问题：给定一个无向图 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 和整数 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span>，判定是否 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 有一个大小为 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 的 clique。
**定理：** <span class="course-math" data-tex="\mathrm{DCLIQUE}\in \mathrm{NPC}" data-display="false"><code>\mathrm{DCLIQUE}\in \mathrm{NPC}</code></span>。
- 证明 <span class="course-math" data-tex="\mathrm{DCLIQUE}\in NP" data-display="false"><code>\mathrm{DCLIQUE}\in NP</code></span>：证书 certificate 就是一个顶点集 <span class="course-math" data-tex="V&#x27;\subseteq V" data-display="false"><code>V&#x27;\subseteq V</code></span>，且 <span class="course-math" data-tex="\lvert V&#x27; \rvert=k" data-display="false"><code>\lvert V&#x27; \rvert=k</code></span>，那么可以在多项式时间内验证它可以是一个完全子图：只需验证它们之间的边都在 <span class="course-math" data-tex="E" data-display="false"><code>E</code></span> 中。
- 证明 <span class="course-math" data-tex="\mathrm{3SAT}\leq _{P}\mathrm{DCLIQUE}" data-display="false"><code>\mathrm{3SAT}\leq _{P}\mathrm{DCLIQUE}</code></span>：需要找一个多项式时间的从 <span class="course-math" data-tex="3\mathrm{SAT}" data-display="false"><code>3\mathrm{SAT}</code></span> 到 <span class="course-math" data-tex="\mathrm{DCLIQUE}" data-display="false"><code>\mathrm{DCLIQUE}</code></span> 的变换。对于一个 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 个 clauses 的 <span class="course-math" data-tex="\mathrm{3SAT}" data-display="false"><code>\mathrm{3SAT}</code></span> 的 input，定义这样一个图：clause 内部没有连边，clause 之间的顶点都有连边，除了一个变量和它的 negation 不连边。于是一个 satisfiable 赋值可以映射到一个大小为 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 的 clique，clique 也可以反过来对应到一个赋值。下图是一个 <span class="course-math" data-tex="3" data-display="false"><code>3</code></span> 个 clause 的情况，对应

<span class="course-math course-math-display" data-tex="\phi = C_1 \land C_2 \land C_3" data-display="true"><code>\phi = C_1 \land C_2 \land C_3</code></span>
<span class="course-math course-math-display" data-tex="C_1 = (x_1 \lor \neg x_2 \lor \neg x_3), \ C_2 = (\neg x_1 \lor x_2 \lor x_3), \ C_3 = (x_1 \lor x_2 \lor x_3)" data-display="true"><code>C_1 = (x_1 \lor \neg x_2 \lor \neg x_3), \ C_2 = (\neg x_1 \lor x_2 \lor x_3), \ C_3 = (x_1 \lor x_2 \lor x_3)</code></span>
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Algorithm%20-%20%E7%AE%97%E6%B3%95.png' | relative_url }}{% raw %}" alt="Algorithm - 算法" width="314" height="244" loading="lazy" decoding="async">


### DVC 问题
{: #section-9 }


顶点覆盖（vertex cover）：一个顶点集，使得图中的每条边都关联了至少一个集合中的顶点。
VC 问题：找到一个图的最小的顶点覆盖。
DVC 问题：顶点覆盖问题的判定性版本，即判定是否存在一个大小为 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 的顶点覆盖。
**定理：** <span class="course-math" data-tex="\mathrm{DVC}\in \mathrm{NPC}" data-display="false"><code>\mathrm{DVC}\in \mathrm{NPC}</code></span>。
- 证明 <span class="course-math" data-tex="\mathrm{DVC}\in NP" data-display="false"><code>\mathrm{DVC}\in NP</code></span>：证书 certificate 就是一个大小为 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 的顶点集 <span class="course-math" data-tex="C" data-display="false"><code>C</code></span>，暴力检查这是否是一个顶点覆盖是多项式时间 <span class="course-math" data-tex="O(ke)" data-display="false"><code>O(ke)</code></span> 的。
- 证明 <span class="course-math" data-tex="\mathrm{DCLIQUE}\leq _{P}\mathrm{DVC}" data-display="false"><code>\mathrm{DCLIQUE}\leq _{P}\mathrm{DVC}</code></span>：对于 <span class="course-math" data-tex="\mathrm{DCLIQUE}" data-display="false"><code>\mathrm{DCLIQUE}</code></span> 的输入 <span class="course-math" data-tex="G=(V,E)" data-display="false"><code>G=(V,E)</code></span>，考虑它的补图（complement graph）<span class="course-math" data-tex="\overline{G}=(V,\overline{E})" data-display="false"><code>\overline{G}=(V,\overline{E})</code></span>，那么一个 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 中大小为 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 的 clique <span class="course-math" data-tex="C" data-display="false"><code>C</code></span> 就等价于一个 <span class="course-math" data-tex="\overline{G}" data-display="false"><code>\overline{G}</code></span> 中大小为 <span class="course-math" data-tex="\lvert V \rvert-k" data-display="false"><code>\lvert V \rvert-k</code></span> 的顶点覆盖 <span class="course-math" data-tex="V\setminus C" data-display="false"><code>V\setminus C</code></span>。（另外，也等价于 <span class="course-math" data-tex="\overline{G}" data-display="false"><code>\overline{G}</code></span> 中的大小为 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 的独立集）。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Algorithm%20-%20%E7%AE%97%E6%B3%95-4.webp' | relative_url }}{% raw %}" alt="Algorithm - 算法-4" width="516" height="180" loading="lazy" decoding="async">
VC 问题的一个近似算法：不断拿出两端顶点**都还没有被选**的边，把它的两端顶点选进顶点覆盖中。

<pre class="course-pseudocode">\begin{algorithm}
\caption{Approx-Vertex-Cover($G=(V, E)$)}
\begin{algorithmic}
  \Procedure{Approx-Vertex-Cover}{$G=(V, E)$}
    \State $C =$ empty-set;
    \State $E&#x27; = E$;
    \While{$E&#x27;$ is not empty}
      \State let $(u, v)$ be any edge in $E&#x27;$ \Comment{$(*)$};
      \State add $u$ and $v$ to $C$;
      \State remove from $E&#x27;$ all edges incident to $u$ or $v$;
    \EndWhile
    \Return $C$;
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

**定理：** 这个算法是一个 2-approximation 算法，即
<span class="course-math course-math-display" data-tex="\frac{\lvert C \rvert}{\lvert C^{*} \rvert} \leq2" data-display="true"><code>\frac{\lvert C \rvert}{\lvert C^{*} \rvert} \leq2</code></span>
证明：
- 观察到这个算法会选择到的边集是一个极大匹配 <span class="course-math" data-tex="M" data-display="false"><code>M</code></span>，也就是说，<span class="course-math" data-tex="M" data-display="false"><code>M</code></span> 中没有两条边关联同一个顶点。所以一个点最多只能覆盖 <span class="course-math" data-tex="M" data-display="false"><code>M</code></span> 中的一条边。
- 最优的顶点覆盖必须覆盖 <span class="course-math" data-tex="M" data-display="false"><code>M</code></span> 中的每条边，所以 <span class="course-math" data-tex="\lvert C^{*} \rvert \geq \lvert M \rvert" data-display="false"><code>\lvert C^{*} \rvert \geq \lvert M \rvert</code></span>。而这个算法会返回一个大小为 <span class="course-math" data-tex="2\lvert M \rvert" data-display="false"><code>2\lvert M \rvert</code></span> 的顶点集。因此 <span class="course-math" data-tex="\lvert C \rvert\leq2\lvert C^{*} \rvert" data-display="false"><code>\lvert C \rvert\leq2\lvert C^{*} \rvert</code></span>。
{% endraw %}
