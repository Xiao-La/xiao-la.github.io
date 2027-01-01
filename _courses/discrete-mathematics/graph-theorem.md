---
title: "Graph Theorem - 图论"
course_id: "discrete-mathematics"
course_title: "离散数学"
section: ""
status: "completed"
created_at: "2026-11-25T20:35:00+08:00"
updated_at: "2027-01-01T16:35:35+08:00"
reference: false
order: 10
layout: "course"
permalink: "/courses/discrete-mathematics/graph-theorem/"
course_page: true
doc_type: "note"
description: "离散数学 · Graph Theorem - 图论"
excerpt: "离散数学 · Graph Theorem - 图论"
---

{% raw %}

图包括顶点（Vertices）的集合 <span class="course-math" data-tex="V" data-display="false"><code>V</code></span>，边（Edges）的集合 <span class="course-math" data-tex="E" data-display="false"><code>E</code></span>。每个边关联了 1 或 2 个端点（Endpoints），记作 <span class="course-math" data-tex="G=(V,E)" data-display="false"><code>G=(V,E)</code></span>。区分这两个概念：
- 点和边相连的关系，叫做关联（Incident）。（An edge is incident to / connects its endpoints）
- 点与点之间的关系，叫做相邻（Adjacent）。

有重边叫做重图（Multigraph），有环边叫做伪图（Pseudograph）。都没有叫做简单图（Simple graph）。
完全图：每两个点之间都有边。

**无向图（Undirected Graph）**：两个节点叫做相邻/邻居（Adjacent/Neighbors），如果有一条边关联它们。

图 <span class="course-math" data-tex="G=(V,E)" data-display="false"><code>G=(V,E)</code></span> 中，顶点 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的所有邻居的集合记作 <span class="course-math" data-tex="N(v)" data-display="false"><code>N(v)</code></span>（neighborhood of <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>）。对于 <span class="course-math" data-tex="V" data-display="false"><code>V</code></span> 的子集 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span>，记 <span class="course-math" data-tex="N(A)" data-display="false"><code>N(A)</code></span> 为所有至少与 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span> 中的一个顶点相邻的顶点的集合。

定义无向图中一个顶点的 **度（Degree）：** 与这个顶点关联的边的数量（环边贡献两个），记作 <span class="course-math" data-tex="\mathrm{deg}(v)" data-display="false"><code>\mathrm{deg}(v)</code></span>。

**握手定理（Handshaking theorem）：** 对于无向图 <span class="course-math" data-tex="G=(V,E)" data-display="false"><code>G=(V,E)</code></span>，边的条数为 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span>，那么
<span class="course-math course-math-display" data-tex="2m= \sum _{v\in V} \mathrm{deg}(v)" data-display="true"><code>2m= \sum _{v\in V} \mathrm{deg}(v)</code></span>
**正则图（Regular Graph）：** 所有顶点的度相同，那么由握手定理，有 <span class="course-math" data-tex="\mathrm{deg}(v)= \frac{2\lvert E \rvert}{\lvert V \rvert}" data-display="false"><code>\mathrm{deg}(v)= \frac{2\lvert E \rvert}{\lvert V \rvert}</code></span>。
**推论：** 无向图中，奇度数的顶点个数为偶数。<span class="course-math" data-tex="2m=\sum _{v\in V_{\text{odd}}}\mathrm{deg}(v)+\sum _{v\in V_{\text{even}}}\mathrm{deg}(v)" data-display="false"><code>2m=\sum _{v\in V_{\text{odd}}}\mathrm{deg}(v)+\sum _{v\in V_{\text{even}}}\mathrm{deg}(v)</code></span>，由此得知。

**有向图（Directed Graph）：** 每个边是一个顶点的有序对 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span>。这条边从 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 出发（start at <span class="course-math" data-tex="u" data-display="false"><code>u</code></span>），从 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 终止（end at <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>）。我们说 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 是 initial vertex of the edge，说 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> is adjacent to <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>；说 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是 terminal vertex of this edge，说 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> is adjacent from <span class="course-math" data-tex="u" data-display="false"><code>u</code></span>。

有向图的顶点就有入度（in-degree）<span class="course-math" data-tex="\mathrm{deg}^{-}(v)" data-display="false"><code>\mathrm{deg}^{-}(v)</code></span> 和出度（out-degree）<span class="course-math" data-tex="\mathrm{deg}^{+}(v)" data-display="false"><code>\mathrm{deg}^{+}(v)</code></span> 的区别。

定理：<span class="course-math" data-tex="\sum _{v\in V}\mathrm{deg}^{-}(v)=\sum _{v\in V}\mathrm{deg}^{+}(v)=\lvert E \rvert" data-display="false"><code>\sum _{v\in V}\mathrm{deg}^{-}(v)=\sum _{v\in V}\mathrm{deg}^{+}(v)=\lvert E \rvert</code></span>。

**完全图（Complete Graph）<span class="course-math" data-tex="K_{n}" data-display="false"><code>K_{n}</code></span>：** 一个简单图，每一对不同顶点之间都有连边。
（图中是完全图的子图叫 Clique）<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-2.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-2" width="509" height="103" loading="lazy" decoding="async">
环图（Cycle）<span class="course-math" data-tex="C_{n}" data-display="false"><code>C_{n}</code></span>：<span class="course-math" data-tex="\{ v_{1},v_{2} \},\{ v_{2},v_{3} \},\{ v_{3},v_{4} \}, \dots, \{ v_{n},v_{1} \}" data-display="false"><code>\{ v_{1},v_{2} \},\{ v_{2},v_{3} \},\{ v_{3},v_{4} \}, \dots, \{ v_{n},v_{1} \}</code></span>。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-1.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-1" width="570" height="157" loading="lazy" decoding="async">
轮图（Wheel）<span class="course-math" data-tex="W_{n}" data-display="false"><code>W_{n}</code></span>：环图加上一个额外的顶点。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论" width="545" height="157" loading="lazy" decoding="async"><span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 立方体 <span class="course-math" data-tex="Q_{n}" data-display="false"><code>Q_{n}</code></span> (n-dimensional hypercube, or n-cube)：相邻顶点之间有一位不同。是一个正则图，<span class="course-math" data-tex="\lvert V \rvert=2^{n},\lvert E \rvert=n\cdot2^{n-1}" data-display="false"><code>\lvert V \rvert=2^{n},\lvert E \rvert=n\cdot2^{n-1}</code></span>。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-3.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-3" width="547" height="233" loading="lazy" decoding="async">

类似于集合，图也有子图（subgraph），真子图（proper subgraph），图的并（union of graph）。


## 二分图（Bipartite Graph）与匹配
{: #section-1 }


顶点可以划分为 <span class="course-math" data-tex="V_{1},V_{2}" data-display="false"><code>V_{1},V_{2}</code></span> 两个集合，每条边在 <span class="course-math" data-tex="V_{1}" data-display="false"><code>V_{1}</code></span> 和 <span class="course-math" data-tex="V_{2}" data-display="false"><code>V_{2}</code></span> 的顶点之间连。
另一种定义：可以做二染色（用两种颜色染色顶点，使得相邻的顶点必须染不同的颜色）。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-4.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-4" width="456" height="208" loading="lazy" decoding="async">性质：回路长度（girth）都是偶数且大于等于 4。判定二分图可以试着染色，或者用一些性质，比如找到一个三角形，就不可能是二分图。

- <span class="course-math" data-tex="C_{n}" data-display="false"><code>C_{n}</code></span> 在 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 是偶数的时候是二分图。
- <span class="course-math" data-tex="Q_{n}" data-display="false"><code>Q_{n}</code></span> 是二分图。（用比特串中 1 的个数的奇偶性来划分）

**完全二分图（Complete Bipartite Graph）：** <span class="course-math" data-tex="K_{m,n}" data-display="false"><code>K_{m,n}</code></span>，<span class="course-math" data-tex="\lvert V_{1} \rvert=m,\lvert V_{2} \rvert=n" data-display="false"><code>\lvert V_{1} \rvert=m,\lvert V_{2} \rvert=n</code></span>，每一对 <span class="course-math" data-tex="V_{1},V_{2}" data-display="false"><code>V_{1},V_{2}</code></span> 的顶点都有连边。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-5.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-5" width="585" height="252" loading="lazy" decoding="async">
一些拓展
- LDPC Code
- Ramsey number <span class="course-math" data-tex="R(3,3)=6" data-display="false"><code>R(3,3)=6</code></span>：六个人，要么有三个人互相认识，要么有三个人互相不认识。<span class="course-math" data-tex="R(m,n)" data-display="false"><code>R(m,n)</code></span> 就是最少需要几个人使得要么 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 个人互相认识，要么有 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 个人互相不认识。这个特例的证明考虑用红边表示认识，蓝边表示不认识，在 <span class="course-math" data-tex="K_{6}" data-display="false"><code>K_{6}</code></span> 中去看同颜色边必然围成三角形。
- 极值组合问题（Extremal Combinatorics）：Ramsey / Turan 型

**匹配（match）：** 一个边的子集 <span class="course-math" data-tex="M" data-display="false"><code>M</code></span>，使得没有两条边关联了相同的顶点。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-6.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-6" width="418" height="212" loading="lazy" decoding="async">
**最大匹配（Maximum matching）：** 一个边数最多的匹配。
从 <span class="course-math" data-tex="V_{1}" data-display="false"><code>V_{1}</code></span> 到 <span class="course-math" data-tex="V_{2}" data-display="false"><code>V_{2}</code></span> 的 **二分图的完全匹配（Complete matching in a bipartite）：** 每个 <span class="course-math" data-tex="V_{1}" data-display="false"><code>V_{1}</code></span> 中的顶点都是一个匹配中的边的端点，也就是说 <span class="course-math" data-tex="\lvert M \rvert=\lvert V_{1} \rvert" data-display="false"><code>\lvert M \rvert=\lvert V_{1} \rvert</code></span>。
Hall's marriage theorem（Philip Hall, 1935）（教材 P.659–661）
- 二分图 <span class="course-math" data-tex="G = (V, E)" data-display="false"><code>G = (V, E)</code></span> 分为 <span class="course-math" data-tex="(V_1, V_2)" data-display="false"><code>(V_1, V_2)</code></span> 有一个 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 到 <span class="course-math" data-tex="V_2" data-display="false"><code>V_2</code></span> 的完全匹配，当且仅当 <span class="course-math" data-tex="\lvert N(A)\rvert\geq \lvert A\rvert" data-display="false"><code>\lvert N(A)\rvert\geq \lvert A\rvert</code></span> 对任何 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 的子集 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span>。
- 证明 only if 是容易的，有完全匹配，那么每个 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 中的顶点都有一条边连到 <span class="course-math" data-tex="V_2" data-display="false"><code>V_2</code></span> 中的一个（互不相同的）顶点，自然有 <span class="course-math" data-tex="\lvert N(A)\rvert\geq \lvert A\rvert" data-display="false"><code>\lvert N(A)\rvert\geq \lvert A\rvert</code></span>。
- 证明 if 需要对 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 中的顶点个数做强归纳法。
  - Base Case：<span class="course-math" data-tex="\lvert V_1\rvert= 1" data-display="false"><code>\lvert V_1\rvert= 1</code></span>（唯一顶点至少有 1 个邻居，取该边即可）。
  - I.H.：对 <span class="course-math" data-tex="\lvert V_1\rvert= j \leq k" data-display="false"><code>\lvert V_1\rvert= j \leq k</code></span>，“<span class="course-math" data-tex="\lvert N(A)\rvert\geq \lvert A\rvert, \forall A \subseteq V_1 \to" data-display="false"><code>\lvert N(A)\rvert\geq \lvert A\rvert, \forall A \subseteq V_1 \to</code></span> 存在完全匹配”成立。
  - I.S.：对于二分图 <span class="course-math" data-tex="H = (W, F)" data-display="false"><code>H = (W, F)</code></span>，划分 <span class="course-math" data-tex="(W_1, W_2)" data-display="false"><code>(W_1, W_2)</code></span> 且 <span class="course-math" data-tex="\lvert W_1\rvert= k + 1" data-display="false"><code>\lvert W_1\rvert= k + 1</code></span>，分两种情况讨论：
    - **Case (i)**：对所有 <span class="course-math" data-tex="1 \leq j \leq k" data-display="false"><code>1 \leq j \leq k</code></span>，<span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 中任意 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span> 个顶点组成的子集在 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 中都至少有 <span class="course-math" data-tex="j + 1" data-display="false"><code>j + 1</code></span> 个邻居。
      - 任取 <span class="course-math" data-tex="v \in W_1" data-display="false"><code>v \in W_1</code></span> 及其一个邻居 <span class="course-math" data-tex="w \in W_2" data-display="false"><code>w \in W_2</code></span>，删去 <span class="course-math" data-tex="v, w" data-display="false"><code>v, w</code></span> 及其关联边得到子图 <span class="course-math" data-tex="(W_1 - \{v\}, W_2 - \{w\})" data-display="false"><code>(W_1 - \{v\}, W_2 - \{w\})</code></span>（删去 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 后每个 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span>-子集仍至少有 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span> 个邻居）。
      - 由 I.H.，<span class="course-math" data-tex="(W_1 - \{v\}, W_2 - \{w\})" data-display="false"><code>(W_1 - \{v\}, W_2 - \{w\})</code></span> 存在完全匹配；再并上边 <span class="course-math" data-tex="\{v, w\}" data-display="false"><code>\{v, w\}</code></span> 即得 <span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 到 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 的完全匹配。
    - **Case (ii)**：存在某个 <span class="course-math" data-tex="1 \leq j \leq k" data-display="false"><code>1 \leq j \leq k</code></span> 和 <span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 的子集 <span class="course-math" data-tex="W_1&#x27;" data-display="false"><code>W_1&#x27;</code></span>（<span class="course-math" data-tex="\lvert W_1&#x27;\rvert= j" data-display="false"><code>\lvert W_1&#x27;\rvert= j</code></span>），它在 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 中恰好有 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span> 个邻居，记邻居集为 <span class="course-math" data-tex="W_2&#x27;" data-display="false"><code>W_2&#x27;</code></span>。
      - 由 I.H.，存在 <span class="course-math" data-tex="W_1&#x27;" data-display="false"><code>W_1&#x27;</code></span> 到 <span class="course-math" data-tex="W_2&#x27;" data-display="false"><code>W_2&#x27;</code></span> 的完全匹配。
      - 考虑剩余子图 <span class="course-math" data-tex="K = (W_1 - W_1&#x27;, W_2 - W_2&#x27;)" data-display="false"><code>K = (W_1 - W_1&#x27;, W_2 - W_2&#x27;)</code></span>，可反证其满足 <span class="course-math" data-tex="\lvert N_K(A)\rvert\geq \lvert A\rvert" data-display="false"><code>\lvert N_K(A)\rvert\geq \lvert A\rvert</code></span>：若不然，存在 <span class="course-math" data-tex="t" data-display="false"><code>t</code></span> 个点（<span class="course-math" data-tex="1 \leq t \leq k + 1 - j" data-display="false"><code>1 \leq t \leq k + 1 - j</code></span>）的子集 <span class="course-math" data-tex="B \subseteq W_1 - W_1&#x27;" data-display="false"><code>B \subseteq W_1 - W_1&#x27;</code></span> 满足 <span class="course-math" data-tex="\lvert N_K(B)\rvert&lt; t" data-display="false"><code>\lvert N_K(B)\rvert&lt; t</code></span>，则 <span class="course-math" data-tex="W_1&#x27; \cup B" data-display="false"><code>W_1&#x27; \cup B</code></span> 共 <span class="course-math" data-tex="j + t" data-display="false"><code>j + t</code></span> 个点在 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 中的邻居数少于 <span class="course-math" data-tex="j + t" data-display="false"><code>j + t</code></span>，与假设矛盾。
      - 由 I.H.，<span class="course-math" data-tex="K" data-display="false"><code>K</code></span> 也存在完全匹配；将两个完全匹配合并，即得 <span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 到 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 的完全匹配。（教材 P.660–661）

扩展
- 匈牙利算法 / Edmonds Algorithm 求最大匹配
- Kuhn & Munkres：边有权重，求 OPT matching
- Tutte theorem


## 图的表示
{: #section-2 }


**邻接表（Adjacency list）：** 存每个顶点的邻居。适合稀疏图，有向图。不好表示重边。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-7-graph.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-7-graph" width="169" height="147" loading="lazy" decoding="async">

| Vertex | Adjacent Vertices |
| --- | --- |
| <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> | <span class="course-math" data-tex="b,c,e" data-display="false"><code>b,c,e</code></span> |
| <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> | <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> |
| <span class="course-math" data-tex="c" data-display="false"><code>c</code></span> | <span class="course-math" data-tex="a,d,e" data-display="false"><code>a,d,e</code></span> |
| <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> | <span class="course-math" data-tex="c,e" data-display="false"><code>c,e</code></span> |
| <span class="course-math" data-tex="e" data-display="false"><code>e</code></span> | <span class="course-math" data-tex="a,c,d" data-display="false"><code>a,c,d</code></span> |

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-8-graph.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-8-graph" width="202" height="170" loading="lazy" decoding="async">

| Initial Vertex | Terminal Vertices |
| --- | --- |
| <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> | <span class="course-math" data-tex="b,c,d,e" data-display="false"><code>b,c,d,e</code></span> |
| <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> | <span class="course-math" data-tex="b,d" data-display="false"><code>b,d</code></span> |
| <span class="course-math" data-tex="c" data-display="false"><code>c</code></span> | <span class="course-math" data-tex="a,c,e" data-display="false"><code>a,c,e</code></span> |
| <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> |  |
| <span class="course-math" data-tex="e" data-display="false"><code>e</code></span> | <span class="course-math" data-tex="b,c,d" data-display="false"><code>b,c,d</code></span> |

**邻接矩阵（Adjacency Matrices）：** 有边 <span class="course-math" data-tex="(i,j)" data-display="false"><code>(i,j)</code></span> 则 <span class="course-math" data-tex="a_{ij}=1" data-display="false"><code>a_{ij}=1</code></span>，否则为 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>。若有重边可以用对应位置的数字表示重边的条数。矩阵的大小为 <span class="course-math" data-tex="n^{2}" data-display="false"><code>n^{2}</code></span>。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-9-graph.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-9-graph" width="110" height="132" loading="lazy" decoding="async">
<span class="course-math course-math-display" data-tex="\begin{bmatrix}&#10;0 &amp; 1 &amp; 1 &amp; 1 \\&#10;1 &amp; 0 &amp; 1 &amp; 0 \\&#10;1 &amp; 1 &amp; 0 &amp; 0 \\&#10;1 &amp; 0 &amp; 0 &amp; 0&#10;\end{bmatrix}" data-display="true"><code>\begin{bmatrix}&#10;0 &amp; 1 &amp; 1 &amp; 1 \\&#10;1 &amp; 0 &amp; 1 &amp; 0 \\&#10;1 &amp; 1 &amp; 0 &amp; 0 \\&#10;1 &amp; 0 &amp; 0 &amp; 0&#10;\end{bmatrix}</code></span>
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-10-graph.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-10-graph" width="162" height="154" loading="lazy" decoding="async">
<span class="course-math course-math-display" data-tex="\begin{bmatrix}&#10;0 &amp; 3 &amp; 0 &amp; 2 \\&#10;3 &amp; 0 &amp; 1 &amp; 1 \\&#10;0 &amp; 1 &amp; 1 &amp; 2 \\&#10;2 &amp; 1 &amp; 2 &amp; 0&#10;\end{bmatrix}" data-display="true"><code>\begin{bmatrix}&#10;0 &amp; 3 &amp; 0 &amp; 2 \\&#10;3 &amp; 0 &amp; 1 &amp; 1 \\&#10;0 &amp; 1 &amp; 1 &amp; 2 \\&#10;2 &amp; 1 &amp; 2 &amp; 0&#10;\end{bmatrix}</code></span>
**关联矩阵（Incidence matrices）** 有边 <span class="course-math" data-tex="e_{j}" data-display="false"><code>e_{j}</code></span> 关联 <span class="course-math" data-tex="v_{i}" data-display="false"><code>v_{i}</code></span> 则 <span class="course-math" data-tex="m_{ij}=1" data-display="false"><code>m_{ij}=1</code></span>，否则为 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>。矩阵大小为 <span class="course-math" data-tex="n\cdot m" data-display="false"><code>n\cdot m</code></span>。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-11-graph.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-11-graph" width="265" height="170" loading="lazy" decoding="async">
<span class="course-math course-math-display" data-tex="\begin{bmatrix}&#10;1 &amp; 1 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 0 &amp; 1 &amp; 1 &amp; 0 &amp; 1 \\&#10;0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 \\&#10;1 &amp; 0 &amp; 1 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 1 &amp; 0 &amp; 1 &amp; 1 &amp; 0&#10;\end{bmatrix}" data-display="true"><code>\begin{bmatrix}&#10;1 &amp; 1 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 0 &amp; 1 &amp; 1 &amp; 0 &amp; 1 \\&#10;0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 \\&#10;1 &amp; 0 &amp; 1 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 1 &amp; 0 &amp; 1 &amp; 1 &amp; 0&#10;\end{bmatrix}</code></span>
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-12-graph.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-12-graph" width="261" height="169" loading="lazy" decoding="async">
<span class="course-math course-math-display" data-tex="\begin{bmatrix}&#10;1 &amp; 1 &amp; 1 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 &amp; 1 &amp; 1 &amp; 0 \\&#10;0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 \\&#10;0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 &amp; 0 &amp; 0&#10;\end{bmatrix}" data-display="true"><code>\begin{bmatrix}&#10;1 &amp; 1 &amp; 1 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 &amp; 1 &amp; 1 &amp; 0 \\&#10;0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 &amp; 0 &amp; 0 &amp; 0 \\&#10;0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 \\&#10;0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; 1 &amp; 0 &amp; 0&#10;\end{bmatrix}</code></span>


## 路径与连通性
{: #section-3 }


路径（path）这里指一个边的序列，从 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 一直连到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>。回路（circuit）就是 <span class="course-math" data-tex="u=v" data-display="false"><code>u=v</code></span>。简单路径（simple path）一般指的是没有重复顶点的路径。

连通性（connectivity）：无向图中，两个点之间连通就是有路径。（有路径就有简单路径，删掉环路）。所有顶点之间连通就叫连通图。那么连通无向图中任意两个顶点之间都有简单路径。
连通分量（Connected component）：<span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 的极大连通子图。
有向图：
- 强连通（Strong connected）：对两个顶点，有 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 到 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 的简单路径，也有从 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 到 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 的简单路径。
- 弱连通（Weak connected）：对应的无向图是连通图。

Cut Vertices：删掉之后图就不连通的点。
Cut Edges：删掉之后图就不连通的边。
一个边集合 <span class="course-math" data-tex="E&#x27;" data-display="false"><code>E&#x27;</code></span> 是 edge cut，若 <span class="course-math" data-tex="G-E&#x27;" data-display="false"><code>G-E&#x27;</code></span> 不连通。边连通度 edge connectivity <span class="course-math" data-tex="\lambda(G)" data-display="false"><code>\lambda(G)</code></span> 就是最小的 edge cut 的大小。

长度为 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 的从 <span class="course-math" data-tex="v_{i}" data-display="false"><code>v_{i}</code></span> 到 <span class="course-math" data-tex="v_{j}" data-display="false"><code>v_{j}</code></span> 的路径的数量，等于邻接矩阵的幂 <span class="course-math" data-tex="A^{r}" data-display="false"><code>A^{r}</code></span> 的 <span class="course-math" data-tex="(i,j)" data-display="false"><code>(i,j)</code></span> 分量。（用归纳法证明）


## 图的同构（Isomorphism）
{: #section-4 }


<span class="course-math" data-tex="G_{1}=(V_{1},E_{1}),G_{2}=(V_{2},E_{2})" data-display="false"><code>G_{1}=(V_{1},E_{1}),G_{2}=(V_{2},E_{2})</code></span>，那么如果存在双射 <span class="course-math" data-tex="f:V_{1}\to V_{2}" data-display="false"><code>f:V_{1}\to V_{2}</code></span>，且
<span class="course-math course-math-display" data-tex="u\sim v \leftrightarrow f(u)\sim f(v)" data-display="true"><code>u\sim v \leftrightarrow f(u)\sim f(v)</code></span>
其中 <span class="course-math" data-tex="\sim" data-display="false"><code>\sim</code></span> 表示顶点之间相邻。那么说 <span class="course-math" data-tex="G_{1},G_{2}" data-display="false"><code>G_{1},G_{2}</code></span> 同构（Isomorphic），这个映射就叫 isomorphism。这相当于保持了顶点之间的连通性。不变量：
- <span class="course-math" data-tex="\lvert V \rvert" data-display="false"><code>\lvert V \rvert</code></span>
- <span class="course-math" data-tex="\lvert E \rvert" data-display="false"><code>\lvert E \rvert</code></span>
- degree sequence
- 特定长度的 path / circuit 的存在性和数量
- ...

如果这些量不同，那么不可能同构。
如果这些不变量一样，可以尝试通过路径 / degree sequence 来构建双射。
图同构的判定问题是困难的，目前不清楚是不是 NPC，不过主流观点认为不是。


## 欧拉回路（Euler Circuit）
{: #section-5 }


图论的起始：1736 年欧拉研究 Konigsberg seven-bridge problem。

欧拉路径（Euler Path）：一个简单路径，包含图中所有边。
欧拉回路（Euler Circuit）：一个简单回路，包含图中所有边。
这里的 “Simple” 可以包含重复的顶点。

有欧拉回路 <span class="course-math" data-tex="\Leftrightarrow" data-display="false"><code>\Leftrightarrow</code></span> 图连通，每个顶点的度数都是偶数。
- <span class="course-math" data-tex="\Rightarrow" data-display="false"><code>\Rightarrow</code></span>：回路每经过一个顶点，都会给这个顶点贡献度数 2；由于起点和终点一样，也会给这个顶点贡献度数 2。
- <span class="course-math" data-tex="\Leftarrow" data-display="false"><code>\Leftarrow</code></span>：若满足条件，有这样一个找欧拉回路的算法：

<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Euler}{$G$: connected multigraph with all vertices of even degree}
    \State $\mathit{circuit} :=$ a circuit in $G$ beginning at an arbitrarily chosen vertex with edges successively added to form a path that returns to this vertex
    \State $H :=$ $G$ with the edges of this circuit removed
    \While{$H$ has edges}
      \State $\mathit{subcircuit} :=$ a circuit in $H$ beginning at a vertex in $H$ that also is an endpoint of an edge in $\mathit{circuit}$
      \State $H :=$ $H$ with edges of $\mathit{subcircuit}$ and all isolated vertices removed
      \State $\mathit{circuit} :=$ $\mathit{circuit}$ with $\mathit{subcircuit}$ inserted at the appropriate vertex
    \EndWhile
    \Return $\mathit{circuit}$ \Comment{$\mathit{circuit}$ is an Euler circuit}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
有欧拉路径 <span class="course-math" data-tex="\Leftrightarrow" data-display="false"><code>\Leftrightarrow</code></span> 图连通，有且仅有两个顶点的度数是奇数。
- <span class="course-math" data-tex="\Rightarrow" data-display="false"><code>\Rightarrow</code></span>：路径每经过一个中间顶点，都会给这个顶点贡献度数 2；起点和终点各额外贡献 1。
- <span class="course-math" data-tex="\Leftarrow" data-display="false"><code>\Leftarrow</code></span>：和上面的算法类似。

相关问题：(k-Postman) Chinese Postman Problem


## 哈密顿回路（Hamilton Circuit）
{: #section-6 }


哈密顿回路（Hamilton Circuit）：一个回路，经过每个顶点恰好一次。
哈密顿路径（Hamilton Path）：一个路径，经过每个顶点恰好一次。

没有什么简单的充要条件可以判定哈密顿回路的存在性。
一些充分条件（条件太强了，没那么好用）：
- **Dirac's Theorem：** 如果 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 是一个 <span class="course-math" data-tex="n\geq3" data-display="false"><code>n\geq3</code></span> 个顶点的简单图，每个顶点的度数 <span class="course-math" data-tex="\geq n / 2" data-display="false"><code>\geq n / 2</code></span>，那么 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 有哈密顿回路。
- **Ore's Theorem：** <span class="course-math" data-tex="\mathrm{deg}(u)+\mathrm{deg}(v)\geq n" data-display="false"><code>\mathrm{deg}(u)+\mathrm{deg}(v)\geq n</code></span> 对于每一对不相邻的顶点。

哈密顿路径的存在性是 NPC 问题。

习题：证明 <span class="course-math" data-tex="Q_{n}(n\geq2)" data-display="false"><code>Q_{n}(n\geq2)</code></span> 有哈密顿回路。

相关问题：
TSP（判定性版本是 NPC 的）
在 <span class="course-math" data-tex="6\times6" data-display="false"><code>6\times6</code></span> 棋盘中 Knight 遍历所有格子并回到起点。（<span class="course-math" data-tex="5\times5" data-display="false"><code>5\times5</code></span> 不行）


## 最短路问题（Shortest Path Problems）
{: #section-7 }


带权图（Weighted Graph）：<span class="course-math" data-tex="G^{\alpha}" data-display="false"><code>G^{\alpha}</code></span>，其中有一个权重函数（weight function）<span class="course-math" data-tex="\alpha:E\to \mathbb{R}" data-display="false"><code>\alpha:E\to \mathbb{R}</code></span>。一个路径的权重是 <span class="course-math" data-tex="\alpha(P)=\sum _{i=1}^{k}\alpha(e_{i})" data-display="false"><code>\alpha(P)=\sum _{i=1}^{k}\alpha(e_{i})</code></span>，其中 <span class="course-math" data-tex="P=e_{1}e_{2} \dots e_{k}" data-display="false"><code>P=e_{1}e_{2} \dots e_{k}</code></span>。最小带权距离就是两点之间最小的路径权重。

单源最短路（The Single-Source Shortest Paths, SSSP），对于非负权重的边，有 Dijkstra's Algorithm：
- 令 <span class="course-math" data-tex="d(v_{0})=0" data-display="false"><code>d(v_{0})=0</code></span>（起点），其他的 <span class="course-math" data-tex="d(v)=\infty" data-display="false"><code>d(v)=\infty</code></span>，令 <span class="course-math" data-tex="S=\varnothing" data-display="false"><code>S=\varnothing</code></span>。
- 不断引入不在 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 中且 <span class="course-math" data-tex="d(v)" data-display="false"><code>d(v)</code></span> 最小的新的节点 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>，用它来更新所有相邻的顶点 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span>：<span class="course-math" data-tex="d(u)\leftarrow \min \{ d(u),d(v)+\alpha(u,v) \}" data-display="false"><code>d(u)\leftarrow \min \{ d(u),d(v)+\alpha(u,v) \}</code></span>，再把 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 加进 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 中，直到 <span class="course-math" data-tex="S=V" data-display="false"><code>S=V</code></span>。

复杂度：
- 用数组每次找最小的 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>，需要 <span class="course-math" data-tex="O(n^{2})" data-display="false"><code>O(n^{2})</code></span>。
- 斐波那契堆优化，需要 <span class="course-math" data-tex="O(m+n\log n)" data-display="false"><code>O(m+n\log n)</code></span>。

对于有负权重的边的图，有 Bellman-Ford algorithm <span class="course-math" data-tex="O(nm)" data-display="false"><code>O(nm)</code></span>。

单源最短路，2025 Duan Ran 等人改进到 <span class="course-math" data-tex="O(m\log ^{2 / 3}n)" data-display="false"><code>O(m\log ^{2 / 3}n)</code></span>。


## 平面图（Planar Graphs）
{: #section-8 }


如果一个图可以被画在一个平面上，使得没有交叉的边，那么它就叫平面图（Planar Graph），这个画法就是这个图的平面表示（Planar representation）。
例如 <span class="course-math" data-tex="K_{4}" data-display="false"><code>K_{4}</code></span> 就是平面图。要证明是平面图，找到一种画法就好。
要证明不是平面图，需要用到一些平面图的**必要条件**，或用 Kuratowski's Theorem。

**欧拉公式（Euler's Formula）**：如果 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 是一个连通的平面图，那么 <span class="course-math" data-tex="r=e-v+2" data-display="false"><code>r=e-v+2</code></span>，其中 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 是平面表示中被图分成的区域个数（面数），<span class="course-math" data-tex="e" data-display="false"><code>e</code></span> 是边数，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是顶点数。
- 证明：对边的条数做数学归纳法。
- Base Case：<span class="course-math" data-tex="e=1,v=2,r=1" data-display="false"><code>e=1,v=2,r=1</code></span>，满足等式。
- I.H.：<span class="course-math" data-tex="r_{k}=e_{k}-v_{k}+2" data-display="false"><code>r_{k}=e_{k}-v_{k}+2</code></span> 对 <span class="course-math" data-tex="G_{k}" data-display="false"><code>G_{k}</code></span>。
- I.S.：比 <span class="course-math" data-tex="G_{k}" data-display="false"><code>G_{k}</code></span> 多一条边。
  - Case 1：顶点个数不变。这时候 <span class="course-math" data-tex="r_{k+1}=r_{k}+1,e_{k+1}=e_{k}+1,v_{k+1}=v_{k}" data-display="false"><code>r_{k+1}=r_{k}+1,e_{k+1}=e_{k}+1,v_{k+1}=v_{k}</code></span>，等式仍然成立。
  - Case 2：顶点个数多 1。这时候 <span class="course-math" data-tex="r_{k+1}=r_{k},e_{k+1}=e_{k}+1,v_{k+1}=v_{k}+1" data-display="false"><code>r_{k+1}=r_{k},e_{k+1}=e_{k}+1,v_{k+1}=v_{k}+1</code></span>，等式仍然成立。

定义区域的度（degree of a region）：这个区域边界的边数。如果一条边在边界出现了两次，就给度贡献 2。这里也有握手定理：<span class="course-math" data-tex="2e=\sum _{R}\mathrm{deg}(R)" data-display="false"><code>2e=\sum _{R}\mathrm{deg}(R)</code></span>。

**推论 1：** 若 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 是一个连通的简单平面图，且 <span class="course-math" data-tex="v\geq3" data-display="false"><code>v\geq3</code></span>，那么 <span class="course-math" data-tex="e\leq3v-6" data-display="false"><code>e\leq3v-6</code></span>。
- 每个区域的度至少是 3，那么 <span class="course-math" data-tex="2e=\sum _{R}\mathrm{deg}(R)\geq 3r=3(e-v+2)\implies  e\leq3v-6" data-display="false"><code>2e=\sum _{R}\mathrm{deg}(R)\geq 3r=3(e-v+2)\implies  e\leq3v-6</code></span>。

**推论 2：** 若 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 是一个连通的简单平面图，那么 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 有一个度数不超过 5 的顶点。
- 假设所有顶点的度数都 <span class="course-math" data-tex="\geq6" data-display="false"><code>\geq6</code></span>，那么 <span class="course-math" data-tex="2e=\sum _{v}\mathrm{deg}(v)\geq6v\implies e\geq3v&gt;3v-6" data-display="false"><code>2e=\sum _{v}\mathrm{deg}(v)\geq6v\implies e\geq3v&gt;3v-6</code></span>，与推论 1 矛盾。

**推论 3：** 在一个连通的简单平面图中，如果 <span class="course-math" data-tex="v\geq3" data-display="false"><code>v\geq3</code></span> 且**没有长度为 3 的回路**，那么 <span class="course-math" data-tex="e\leq2v-4" data-display="false"><code>e\leq2v-4</code></span>。
- 这是因为此时 <span class="course-math" data-tex="\mathrm{deg}(R)\geq4" data-display="false"><code>\mathrm{deg}(R)\geq4</code></span>，于是 <span class="course-math" data-tex="2e=\sum _{R}\mathrm{deg}(R)\geq4r=4(e-v+2)\implies e\leq2v-4" data-display="false"><code>2e=\sum _{R}\mathrm{deg}(R)\geq4r=4(e-v+2)\implies e\leq2v-4</code></span>。

<span class="course-math" data-tex="K_{5}" data-display="false"><code>K_{5}</code></span> 不是平面图，可以由推论 1 看出。<span class="course-math" data-tex="K_{3,3}" data-display="false"><code>K_{3,3}</code></span> 不是平面图，可以由推论 3 看出。

**推论：** 柏拉图多面体（Platonic Solid） / 正凸多面体 只有 5 种，面数分别为 <span class="course-math" data-tex="4,6,8,12,20" data-display="false"><code>4,6,8,12,20</code></span>。
- 两个握手定理得到 <span class="course-math" data-tex="pr=qv=2e" data-display="false"><code>pr=qv=2e</code></span>，
- 欧拉公式得到 <span class="course-math" data-tex="r=e-v+2" data-display="false"><code>r=e-v+2</code></span>。
- 这几个式子推出 <span class="course-math" data-tex="\frac{1}{p}+ \frac{1}{q}= \frac{1}{2}+\frac{1}{e}" data-display="false"><code>\frac{1}{p}+ \frac{1}{q}= \frac{1}{2}+\frac{1}{e}</code></span>。
- 这里 <span class="course-math" data-tex="p,q\geq3" data-display="false"><code>p,q\geq3</code></span> 为正整数，要让 <span class="course-math" data-tex="\frac{1}{p}+\frac{1}{q}&gt; \frac{1}{2}" data-display="false"><code>\frac{1}{p}+\frac{1}{q}&gt; \frac{1}{2}</code></span>，<span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 和 <span class="course-math" data-tex="q" data-display="false"><code>q</code></span> 的取值就只有 <span class="course-math" data-tex="(3,3),(3,4),(4,3),(3,5),(5,3)" data-display="false"><code>(3,3),(3,4),(4,3),(3,5),(5,3)</code></span> 这五组，对应五种正多面体。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-14.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-14" width="466" height="130" loading="lazy" decoding="async">凸多面体可以做平面嵌入，也就是说，选定一个面无限扩大，让其他顶点向上面做投影。所以它们是平面图，适用于欧拉公式。

**Kuratowski's Theorem：** 一个图是非平面图，**当且仅当**它有一个同胚于 <span class="course-math" data-tex="K_{3,3}" data-display="false"><code>K_{3,3}</code></span> 或 <span class="course-math" data-tex="K_{5}" data-display="false"><code>K_{5}</code></span> 的子图。
- 同胚（Homeomorphic）：如果一个图是平面图，那么对它做一次 elementary subdivision，也就是把一条边 <span class="course-math" data-tex="\{ u,v \}" data-display="false"><code>\{ u,v \}</code></span> 换成 <span class="course-math" data-tex="\{ u,w \},\{ w,v \}" data-display="false"><code>\{ u,w \},\{ w,v \}</code></span>，其中 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 是一个新顶点，那么得到的图也是平面图。两个图如果都可以从同一个图经过一系列这样的操作得到，那么说它们同胚。

应用：集成电路设计，路网设计


## 图染色（Graph Coloring）
{: #section-9 }


**四色定理（Four-color theorem）：** 任意一个地图可以用 4 个颜色染色，使得相邻的地区颜色不同。（1976, the first computer-aided proof）

定义一个简单图的 **染色（coloring）：** 对每一个顶点赋一个颜色，使得相邻的顶点颜色不同。
定义 **染色数（chromatic number）：** 染色一个图至少需要的颜色种类数，记为 <span class="course-math" data-tex="\chi(G)" data-display="false"><code>\chi(G)</code></span>.

那么四色定理指出：任何平面图的染色数不大于 4。
四色定理的证明十分复杂。

六色定理的证明：
- 不失一般性，假设图是连通的。
- 对顶点个数做归纳法。
- Base Case：对于一个顶点，用任意颜色染色即可。
- I.H.：<span class="course-math" data-tex="\leq k" data-display="false"><code>\leq k</code></span> 个顶点的平面图可以做 6-染色。
- I.S.：对于 <span class="course-math" data-tex="k+1" data-display="false"><code>k+1</code></span> 个顶点的平面图，由上面对平面图的推论，存在一个顶点 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 使得 <span class="course-math" data-tex="\mathrm{deg}(v)\leq5" data-display="false"><code>\mathrm{deg}(v)\leq5</code></span>，那么删掉这个顶点和关联的边，剩下的 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 个顶点可以 6-染色，加回这个顶点，因为它只和 5 个颜色相邻，它还有一个颜色可以选，所以这个图也可以 6-染色。

五色定理的证明：
- 前面与六色定理一样，还是选取那个 <span class="course-math" data-tex="\mathrm{deg}(v)\leq5" data-display="false"><code>\mathrm{deg}(v)\leq5</code></span> 的顶点 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>，剩下的 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 个顶点可以 5-染色，加回这个顶点，接下来对这个顶点进行分类讨论。
- 如果这个顶点度数 <span class="course-math" data-tex="\leq4" data-display="false"><code>\leq4</code></span>，那么它还有颜色可以选。
- 如果这个顶点度数恰是 5，但相邻的顶点没有用尽 5 种颜色，那也还有颜色可以选。
- 如果这个顶点度数恰是 5，但相邻的顶点用尽了 5 种颜色，这种情况就没得选了。考虑只用颜色 1 或颜色 3 染色的顶点构成的子图。一种情况是，与 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 相连的染颜色 1 和 颜色 3 的那两个点在子图中不连通，那么我们可以没有冲突地把其中一边的 1, 3 进行互换，这样就省出了一种颜色：

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-15.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-15" width="597" height="126" loading="lazy" decoding="async">
- 另一种情况是，那两个点形成了回路，那么我们考虑颜色 2 和颜色 4 染色的子图，那么与 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 相连的染颜色 2 和颜色 4 的两个点之间不会有回路（否则图就不是平面图，因为被 1 和 3 的回路围住了）。那对 2 和 4 的其中一个路径上顶点颜色交换一下就省出来了。图会长这样：

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-16.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-16" width="582" height="186" loading="lazy" decoding="async">一些特殊图的染色数：
- <span class="course-math" data-tex="\chi(K_{n})=n" data-display="false"><code>\chi(K_{n})=n</code></span>
- <span class="course-math" data-tex="\chi(K_{m,n})=2" data-display="false"><code>\chi(K_{m,n})=2</code></span>（二分图）
- <span class="course-math" data-tex="\chi(C_{2k})=2" data-display="false"><code>\chi(C_{2k})=2</code></span>（二分图）
- <span class="course-math" data-tex="\chi(C_{2k+1})=3" data-display="false"><code>\chi(C_{2k+1})=3</code></span>

应用：考试时间安排，信道分配

判定性图染色（判定 <span class="course-math" data-tex="\chi(G)\leq k" data-display="false"><code>\chi(G)\leq k</code></span>，<span class="course-math" data-tex="k\geq 3" data-display="false"><code>k\geq 3</code></span>）是 NPC 问题。


## 树
{: #section-10 }


树（tree）是一个**连通且无环**的无向图。
**定理：** 一个无向图是树，当且仅当任意两个顶点之间都有唯一的简单路径。
有根树（rooted tree）：选定一个顶点作为根。
在有根树中，就定义 parent, child, sibling, ancestor, descendant, leaf, internal vertex, subtree 这些概念。

<span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 叉树（<span class="course-math" data-tex="m" data-display="false"><code>m</code></span>-ary tree）：每个 internal vertex 的 children 不超过 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 个。
满 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 叉树（full <span class="course-math" data-tex="m" data-display="false"><code>m</code></span>-ary tree）：每个 internal vertex 的 children 恰好是 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 个。
一个有 <span class="course-math" data-tex="i" data-display="false"><code>i</code></span> 个内部节点的满 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 叉树的顶点个数 <span class="course-math" data-tex="n=im+1" data-display="false"><code>n=im+1</code></span>。另外有 <span class="course-math" data-tex="n=i+l" data-display="false"><code>n=i+l</code></span>，其中 <span class="course-math" data-tex="l" data-display="false"><code>l</code></span> 为叶子节点个数。于是 <span class="course-math" data-tex="n,i,l" data-display="false"><code>n,i,l</code></span> 之间可以二推一。

定义有根树中顶点的 level：它到根的路径长度。
height <span class="course-math" data-tex="h" data-display="false"><code>h</code></span>：所有顶点 level 的最大值。
对于 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 叉树，定义 balanced：所有叶子节点的 level 为 <span class="course-math" data-tex="h" data-display="false"><code>h</code></span> 或 <span class="course-math" data-tex="h-1" data-display="false"><code>h-1</code></span>。
定理：<span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 叉树最多有 <span class="course-math" data-tex="m^{h}" data-display="false"><code>m^{h}</code></span> 个叶子节点。（归纳证明）
推论：对于 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 叉树，<span class="course-math" data-tex="h\geq \lceil \log _{m}l \rceil" data-display="false"><code>h\geq \lceil \log _{m}l \rceil</code></span>。若 full & balanced，则取等。

树有三种遍历方式：前序遍历，中序遍历，后序遍历（preorder, inorder, postorder traversal）
可以通过递归定义。这也等价于：画一个包裹线，前序就是在第一次碰到某个点就访问，中序就是第二次，后序就是最后一次。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-17.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-17" width="390" height="304" loading="lazy" decoding="async">表达式树：一个二叉树，叶子节点是操作数，内部节点是运算符。那么根据对树的遍历方式不同，就会有表达式的不同记号：前缀（Prefix / Polish），中缀（Infix），后缀（Postfix / reverse Polish notation）。中缀需要加括号（否则有歧义），前缀和后缀都不需要，用栈就可以算。


### 生成树（Spanning Tree）
{: #section-11 }


对于一个简单图 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span>，它的一个生成树（spanning tree）是它的一个子图，且是一个包含了 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 所有顶点的树。
**定理：** 一个简单图 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 是连通的，当且仅当它有一个生成树。
- 仅当：若 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 是连通的，只需把所有环破坏了即可得到生成树。
- 当：若有生成树，那 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 显然是连通的，因为这个包含所有顶点的子图都连通了。

找生成树，删边是不高效的，可以不断加边。例如，可以用 DFS 树或 BFS 树作为生成树。

最小生成树（minimum spanning tree, MST）：边权之和最小的生成树。
两个算法：Prim's Algorithm; Kruskal's Algorithm
Prim's Algorithm：维护一个子图 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span>，不断把最小的，且与已经在 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中的顶点关联的，且不会造成环路的边加到 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中。时间复杂度：<span class="course-math" data-tex="O(e\log v)" data-display="false"><code>O(e\log v)</code></span>。正确性的归纳证明：
- I.H.: 每次迭代后，<span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 是某个 MST <span class="course-math" data-tex="M" data-display="false"><code>M</code></span> 的子图。对于 base case 是显然成立的，因为最开始只有一个顶点在 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中。
- I.S.：加上了某个边 <span class="course-math" data-tex="e" data-display="false"><code>e</code></span> 后集合变成了 <span class="course-math" data-tex="T \cup \{ e \}" data-display="false"><code>T \cup \{ e \}</code></span>。若 <span class="course-math" data-tex="e\in M" data-display="false"><code>e\in M</code></span>，那显然 <span class="course-math" data-tex="T \cup \{ e \}\subseteq M" data-display="false"><code>T \cup \{ e \}\subseteq M</code></span>。若 <span class="course-math" data-tex="e\notin M" data-display="false"><code>e\notin M</code></span>，如果加边 <span class="course-math" data-tex="e" data-display="false"><code>e</code></span> 到 <span class="course-math" data-tex="M" data-display="false"><code>M</code></span> 中就会产生一个回路。由于 <span class="course-math" data-tex="e" data-display="false"><code>e</code></span> 有一个 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中的顶点，有一个不在 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中的顶点，那么，在这个回路中，肯定会有某个其他边 <span class="course-math" data-tex="e&#x27;" data-display="false"><code>e&#x27;</code></span> 也恰有一个顶点在 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中。那么把 <span class="course-math" data-tex="M" data-display="false"><code>M</code></span> 中的 <span class="course-math" data-tex="e&#x27;" data-display="false"><code>e&#x27;</code></span> 换成 <span class="course-math" data-tex="e" data-display="false"><code>e</code></span> 得到的 <span class="course-math" data-tex="M&#x27;" data-display="false"><code>M&#x27;</code></span> 也是一个最小生成树，因为 <span class="course-math" data-tex="w(e)\leq w(e&#x27;)" data-display="false"><code>w(e)\leq w(e&#x27;)</code></span>。那么 <span class="course-math" data-tex="T \cup \{ e \} \subseteq M&#x27;" data-display="false"><code>T \cup \{ e \} \subseteq M&#x27;</code></span>。

<pre class="course-pseudocode">\begin{algorithm}
\caption{Prim&#x27;s Algorithm.}
\begin{algorithmic}
  \Procedure{Prim}{$G$: weighted connected undirected graph with $n$ vertices}
    \State $T \gets$ a minimum-weight edge
    \For{$i \gets 1$ \To $n - 2$}
      \State $e \gets$ an edge of minimum weight incident to a vertex in $T$ and not forming a simple circuit in $T$ if added to $T$
      \State $T \gets T$ with $e$ added
    \EndFor
    \State \Return $T$ \{$T$ is a minimum spanning tree of $G$\}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

Kruskal's Algorithm：维护一个子图 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span>，不断把最小的，且不会造成环路的边加到 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中。时间复杂度：<span class="course-math" data-tex="O(e\log e)" data-display="false"><code>O(e\log e)</code></span>。正确性的归纳证明：
- 先定义 <span class="course-math" data-tex="G=(V,E)" data-display="false"><code>G=(V,E)</code></span> 中的一个结构：每个顶点集 <span class="course-math" data-tex="S\subseteq V" data-display="false"><code>S\subseteq V</code></span> 定义一个 cut <span class="course-math" data-tex="(S,\overline{S})" data-display="false"><code>(S,\overline{S})</code></span>。考虑 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 与 <span class="course-math" data-tex="\overline{S}" data-display="false"><code>\overline{S}</code></span> 中的边的集合。
- 定理：对于 <span class="course-math" data-tex="(S,\overline{S})" data-display="false"><code>(S,\overline{S})</code></span> 中边的集合中具有最小边权的那些边 <span class="course-math" data-tex="E&#x27;" data-display="false"><code>E&#x27;</code></span>，任意的 MST 都包含 <span class="course-math" data-tex="E&#x27;" data-display="false"><code>E&#x27;</code></span> 中的某个边。

<pre class="course-pseudocode">\begin{algorithm}
\caption{Kruskal&#x27;s Algorithm.}
\begin{algorithmic}
  \Procedure{Kruskal}{$G$: weighted connected undirected graph with $n$ vertices}
    \State $T :=$ empty graph
    \For{$i := 1$ \To $n - 1$}
      \State $e :=$ any edge in $G$ with smallest weight that does not form a simple circuit when added to $T$
      \State $T := T$ with $e$ added
    \EndFor
    \State \Return $T$ \{$T$ is a minimum spanning tree of $G$\}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
{% endraw %}
