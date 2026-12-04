---
title: "Graph Theorem - 图论"
course_id: "discrete-mathematics"
course_title: "离散数学"
section: ""
status: "updating"
created_at: "2026-11-25T20:35:00+08:00"
updated_at: "2026-12-04T14:27:12+08:00"
reference: false
order: 7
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

**完全图（Complete Graph） <span class="course-math" data-tex="K_{n}" data-display="false"><code>K_{n}</code></span>：**  一个简单图，每一对不同顶点之间都有连边。
（图中是完全图的子图叫 Clique）<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-2.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-2" width="509" height="103" loading="lazy" decoding="async">
环图（Cycle）<span class="course-math" data-tex="C_{n}" data-display="false"><code>C_{n}</code></span>：<span class="course-math" data-tex="\{ v_{1},v_{2} \},\{ v_{2},v_{3} \},\{ v_{3},v_{4} \}, \dots, \{ v_{n},v_{1} \}" data-display="false"><code>\{ v_{1},v_{2} \},\{ v_{2},v_{3} \},\{ v_{3},v_{4} \}, \dots, \{ v_{n},v_{1} \}</code></span>。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-1.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-1" width="570" height="157" loading="lazy" decoding="async">
轮图（Wheel）<span class="course-math" data-tex="W_{n}" data-display="false"><code>W_{n}</code></span>：环图加上一个额外的顶点。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论" width="545" height="157" loading="lazy" decoding="async"><span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 立方体 <span class="course-math" data-tex="Q_{n}" data-display="false"><code>Q_{n}</code></span> (n-dimensional hypercube, or n-cube)：相邻顶点之间有一位不同。是一个正则图，<span class="course-math" data-tex="\lvert V \rvert=2^{n},\lvert E \rvert=n\cdot2^{n-1}" data-display="false"><code>\lvert V \rvert=2^{n},\lvert E \rvert=n\cdot2^{n-1}</code></span>。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-3.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-3" width="547" height="233" loading="lazy" decoding="async">

类似于集合，图也有子图（subgraph），真子图（proper subgraph），图的并（union of graph）。


## 二分图（Bipartite Graph） 与匹配
{: #section-1 }


顶点可以划分为 <span class="course-math" data-tex="V_{1},V_{2}" data-display="false"><code>V_{1},V_{2}</code></span> 两个集合，每条边在 <span class="course-math" data-tex="V_{1}" data-display="false"><code>V_{1}</code></span> 和 <span class="course-math" data-tex="V_{2}" data-display="false"><code>V_{2}</code></span> 的顶点之间连。
另一种定义：可以做二染色（用两种颜色染色顶点，使得相邻的顶点必须染不同的颜色）。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-4.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-4" width="456" height="208" loading="lazy" decoding="async">性质：回路长度（girth）都是偶数且大于等于 4。判定二分图可以试着染色，或者用一些性质，比如找到一个三角形，就不可能是二分图。

- <span class="course-math" data-tex="C_{n}" data-display="false"><code>C_{n}</code></span> 在 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 是偶数的时候是二分图。
- <span class="course-math" data-tex="Q_{n}" data-display="false"><code>Q_{n}</code></span> 是二分图。（用比特串中 1 的个数的奇偶性来划分）

**完全二分图（Complete Bipartite Graph）：** <span class="course-math" data-tex="K_{m,n}" data-display="false"><code>K_{m,n}</code></span>，<span class="course-math" data-tex="\lvert V_{1} \rvert=m,\lvert V_{2} \rvert=n" data-display="false"><code>\lvert V_{1} \rvert=m,\lvert V_{2} \rvert=n</code></span>，每一对 <span class="course-math" data-tex="V_{1},V_{2}" data-display="false"><code>V_{1},V_{2}</code></span> 的顶点都有连边。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-5.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-5" width="585" height="252" loading="lazy" decoding="async">
一些拓展
- LDPC Code
- Ramsey number <span class="course-math" data-tex="R(3,3)=6" data-display="false"><code>R(3,3)=6</code></span> ：六个人，要么有三个人互相认识，要么有三个人互相不认识。<span class="course-math" data-tex="R(m,n)" data-display="false"><code>R(m,n)</code></span> 就是最少需要几个人使得要么 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 个人互相认识，要么有 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 个人互相不认识。这个特例的证明考虑用红边表示认识，蓝边表示不认识，在 <span class="course-math" data-tex="K_{6}" data-display="false"><code>K_{6}</code></span> 中去看同颜色边必然围成三角形。
- 极值组合问题（Extremal Combinatorics）： Ramsey / Turan 型

**匹配（match）：** 一个边的子集 <span class="course-math" data-tex="M" data-display="false"><code>M</code></span>，使得没有两条边关联了相同的顶点。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-6.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-6" width="418" height="212" loading="lazy" decoding="async">
**最大匹配（Maximum matching）：** 一个边数最多的匹配。
从 <span class="course-math" data-tex="V_{1}" data-display="false"><code>V_{1}</code></span> 到 <span class="course-math" data-tex="V_{2}" data-display="false"><code>V_{2}</code></span> 的 **二分图的完全匹配（Complete matching in a bipartite）：** 每个 <span class="course-math" data-tex="V_{1}" data-display="false"><code>V_{1}</code></span> 中的顶点都是一个匹配中的边的端点，也就是说 <span class="course-math" data-tex="\lvert M \rvert=\lvert V_{1} \rvert" data-display="false"><code>\lvert M \rvert=\lvert V_{1} \rvert</code></span>。
Hall's marriage theorem（Philip Hall, 1935）（教材 P.659–661）
- 二分图 <span class="course-math" data-tex="G = (V, E)" data-display="false"><code>G = (V, E)</code></span> 分为 <span class="course-math" data-tex="(V_1, V_2)" data-display="false"><code>(V_1, V_2)</code></span> 有一个 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 到 <span class="course-math" data-tex="V_2" data-display="false"><code>V_2</code></span> 的完全匹配，当且仅当 <span class="course-math" data-tex="&#124;N(A)&#124; \ge &#124;A&#124;" data-display="false"><code>&#124;N(A)&#124; \ge &#124;A&#124;</code></span> 对任何 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 的子集 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span>。
- 证明 only if 是容易的，有完全匹配，那么每个 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 中的顶点都有一条边连到 <span class="course-math" data-tex="V_2" data-display="false"><code>V_2</code></span> 中的一个（互不相同的）顶点，自然有 <span class="course-math" data-tex="&#124;N(A)&#124; \ge &#124;A&#124;" data-display="false"><code>&#124;N(A)&#124; \ge &#124;A&#124;</code></span>。
- 证明 if 需要对 <span class="course-math" data-tex="V_1" data-display="false"><code>V_1</code></span> 中的顶点个数做强归纳法。
  - Base Case：<span class="course-math" data-tex="&#124;V_1&#124; = 1" data-display="false"><code>&#124;V_1&#124; = 1</code></span>（唯一顶点至少有 1 个邻居，取该边即可）。
  - I.H.：对 <span class="course-math" data-tex="&#124;V_1&#124; = j \le k" data-display="false"><code>&#124;V_1&#124; = j \le k</code></span>，“<span class="course-math" data-tex="&#124;N(A)&#124; \ge &#124;A&#124;, \forall A \subseteq V_1 \to" data-display="false"><code>&#124;N(A)&#124; \ge &#124;A&#124;, \forall A \subseteq V_1 \to</code></span> 存在完全匹配”成立。
  - I.S.：对于二分图 <span class="course-math" data-tex="H = (W, F)" data-display="false"><code>H = (W, F)</code></span>，划分 <span class="course-math" data-tex="(W_1, W_2)" data-display="false"><code>(W_1, W_2)</code></span> 且 <span class="course-math" data-tex="&#124;W_1&#124; = k + 1" data-display="false"><code>&#124;W_1&#124; = k + 1</code></span>，分两种情况讨论：
    - **Case (i)**：对所有 <span class="course-math" data-tex="1 \le j \le k" data-display="false"><code>1 \le j \le k</code></span>，<span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 中任意 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span> 个顶点组成的子集在 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 中都至少有 <span class="course-math" data-tex="j + 1" data-display="false"><code>j + 1</code></span> 个邻居。
      - 任取 <span class="course-math" data-tex="v \in W_1" data-display="false"><code>v \in W_1</code></span> 及其一个邻居 <span class="course-math" data-tex="w \in W_2" data-display="false"><code>w \in W_2</code></span>，删去 <span class="course-math" data-tex="v, w" data-display="false"><code>v, w</code></span> 及其关联边得到子图 <span class="course-math" data-tex="(W_1 - \{v\}, W_2 - \{w\})" data-display="false"><code>(W_1 - \{v\}, W_2 - \{w\})</code></span>（删去 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 后每个 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span>-子集仍至少有 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span> 个邻居）。
      - 由 I.H.，<span class="course-math" data-tex="(W_1 - \{v\}, W_2 - \{w\})" data-display="false"><code>(W_1 - \{v\}, W_2 - \{w\})</code></span> 存在完全匹配；再并上边 <span class="course-math" data-tex="\{v, w\}" data-display="false"><code>\{v, w\}</code></span> 即得 <span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 到 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 的完全匹配。
    - **Case (ii)**：存在某个 <span class="course-math" data-tex="1 \le j \le k" data-display="false"><code>1 \le j \le k</code></span> 和 <span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 的子集 <span class="course-math" data-tex="W_1&#x27;" data-display="false"><code>W_1&#x27;</code></span>（<span class="course-math" data-tex="&#124;W_1&#x27;&#124; = j" data-display="false"><code>&#124;W_1&#x27;&#124; = j</code></span>），它在 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 中恰好有 <span class="course-math" data-tex="j" data-display="false"><code>j</code></span> 个邻居，记邻居集为 <span class="course-math" data-tex="W_2&#x27;" data-display="false"><code>W_2&#x27;</code></span>。
      - 由 I.H.，存在 <span class="course-math" data-tex="W_1&#x27;" data-display="false"><code>W_1&#x27;</code></span> 到 <span class="course-math" data-tex="W_2&#x27;" data-display="false"><code>W_2&#x27;</code></span> 的完全匹配。
      - 考虑剩余子图 <span class="course-math" data-tex="K = (W_1 - W_1&#x27;, W_2 - W_2&#x27;)" data-display="false"><code>K = (W_1 - W_1&#x27;, W_2 - W_2&#x27;)</code></span>，可反证其满足 <span class="course-math" data-tex="&#124;N_K(A)&#124; \ge &#124;A&#124;" data-display="false"><code>&#124;N_K(A)&#124; \ge &#124;A&#124;</code></span>：若不然，存在 <span class="course-math" data-tex="t" data-display="false"><code>t</code></span> 个点（<span class="course-math" data-tex="1 \le t \le k + 1 - j" data-display="false"><code>1 \le t \le k + 1 - j</code></span>）的子集 <span class="course-math" data-tex="B \subseteq W_1 - W_1&#x27;" data-display="false"><code>B \subseteq W_1 - W_1&#x27;</code></span> 满足 <span class="course-math" data-tex="&#124;N_K(B)&#124; &lt; t" data-display="false"><code>&#124;N_K(B)&#124; &lt; t</code></span>，则 <span class="course-math" data-tex="W_1&#x27; \cup B" data-display="false"><code>W_1&#x27; \cup B</code></span> 共 <span class="course-math" data-tex="j + t" data-display="false"><code>j + t</code></span> 个点在 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 中的邻居数少于 <span class="course-math" data-tex="j + t" data-display="false"><code>j + t</code></span>，与假设矛盾。
      - 由 I.H.，<span class="course-math" data-tex="K" data-display="false"><code>K</code></span> 也存在完全匹配；将两个完全匹配合并，即得 <span class="course-math" data-tex="W_1" data-display="false"><code>W_1</code></span> 到 <span class="course-math" data-tex="W_2" data-display="false"><code>W_2</code></span> 的完全匹配。（教材 P.660–661）

扩展
- 匈牙利算法 / Edmonds Algorithm 求最大匹配
- Kuhn & Munkres：边有权重，求 OPT matching
- Tutte theorem


## 图的表示
{: #section-2 }


**邻接表（Adjacency list）：** 存每个顶点的邻居。适合稀疏图，有向图。不好表示重边。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-7.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-7" width="314" height="143" loading="lazy" decoding="async"><img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-8.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-8" width="308" height="123" loading="lazy" decoding="async">**邻接矩阵（Adjacency Matrices）：** 有边 <span class="course-math" data-tex="(i,j)" data-display="false"><code>(i,j)</code></span> 则 <span class="course-math" data-tex="a_{ij}=1" data-display="false"><code>a_{ij}=1</code></span>，否则为 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>。若有重边可以用对应位置的数字表示重边的条数。矩阵的大小为 <span class="course-math" data-tex="n^{2}" data-display="false"><code>n^{2}</code></span>。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-9.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-9" width="257" height="128" loading="lazy" decoding="async"><img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-10.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-10" width="297" height="121" loading="lazy" decoding="async">**关联矩阵（Incidence matrices）** 有边 <span class="course-math" data-tex="e_{j}" data-display="false"><code>e_{j}</code></span> 关联 <span class="course-math" data-tex="v_{i}" data-display="false"><code>v_{i}</code></span> 则 <span class="course-math" data-tex="m_{ij}=1" data-display="false"><code>m_{ij}=1</code></span>，否则为 <span class="course-math" data-tex="0" data-display="false"><code>0</code></span>。矩阵大小为 <span class="course-math" data-tex="n\cdot m" data-display="false"><code>n\cdot m</code></span>。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-11.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-11" width="346" height="108" loading="lazy" decoding="async"><img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Theorem%20-%20%E5%9B%BE%E8%AE%BA-12.webp' | relative_url }}{% raw %}" alt="Graph Theorem - 图论-12" width="363" height="105" loading="lazy" decoding="async">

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
{% endraw %}
