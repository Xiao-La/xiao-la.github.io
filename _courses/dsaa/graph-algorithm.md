---
title: "Graph Algorithm"
course_id: "dsaa"
course_title: "数据结构与算法分析"
section: ""
status: "updating"
created_at: "2026-12-01T16:26:46+08:00"
updated_at: "2026-12-04T14:26:56+08:00"
reference: false
order: 6
layout: "course"
permalink: "/courses/dsaa/graph-algorithm/"
course_page: true
doc_type: "note"
description: "数据结构与算法分析 · Graph Algorithm"
excerpt: "数据结构与算法分析 · Graph Algorithm"
---

{% raw %}
对于 <span class="course-math" data-tex="G=(V,E)" data-display="false"><code>G=(V,E)</code></span>，记 <span class="course-math" data-tex="\lvert V \rvert=n,\lvert E \rvert=m" data-display="false"><code>\lvert V \rvert=n,\lvert E \rvert=m</code></span>。


## 图的表示
{: #section-1 }


- 邻接表（Adjacency-List）：对每个顶点保存一个列表，每个列表 <span class="course-math" data-tex="\mathrm{Adj}[u]" data-display="false"><code>\mathrm{Adj}[u]</code></span> 存所有与 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 相邻的顶点。
  - 对于有向图，所有邻接表的长度之和为 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span>；对于无向图，为 <span class="course-math" data-tex="2m" data-display="false"><code>2m</code></span>。
  - input size：<span class="course-math" data-tex="\Theta(n+m)" data-display="false"><code>\Theta(n+m)</code></span>。
- 邻接矩阵（Adjacency-Matrix）：一个 <span class="course-math" data-tex="n\times n" data-display="false"><code>n\times n</code></span> 矩阵，若 <span class="course-math" data-tex="(u,v)\in E" data-display="false"><code>(u,v)\in E</code></span>，则 <span class="course-math" data-tex="a_{uv}=1" data-display="false"><code>a_{uv}=1</code></span>，否则 <span class="course-math" data-tex="a_{uv}=0" data-display="false"><code>a_{uv}=0</code></span>。对于无向图，这是一个对称矩阵。
  - input size：<span class="course-math" data-tex="\Theta(n^{2})" data-display="false"><code>\Theta(n^{2})</code></span>。
我们说一个图是稀疏的（Sparse），若 <span class="course-math" data-tex="m=o(n^{2})" data-display="false"><code>m=o(n^{2})</code></span>，这时候用邻接表更好。我们说一个图是稠密的（Dense），若 <span class="course-math" data-tex="m=\Theta(n^{2})" data-display="false"><code>m=\Theta(n^{2})</code></span>，这时候用邻接矩阵更好。


## BFS
{: #section-2 }


广度优先搜索（Breadth-First search / BFS）：从一个源点（source）出发，可以计算出到每个点要经过的最短边数，构建出 BFS 树（breadth-first tree）。我们每次关注已访问和未访问顶点之间的边界（frontier）。使用一个队列来做。每次取出队首的顶点，然后把它的所有邻居加到队尾。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithm.webp' | relative_url }}{% raw %}" alt="Graph Algorithm" width="623" height="288" loading="lazy" decoding="async">具体来说可以给每个顶点赋予一个颜色来表示状态：白色表示未访问，灰色表示已访问但还需要处理，黑色表示已访问且不需要处理了。每个顶点有属性 <span class="course-math" data-tex="v.colour,v.d,v.\pi" data-display="false"><code>v.colour,v.d,v.\pi</code></span>，这里 <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> 表示到 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 的距离， <span class="course-math" data-tex="\pi" data-display="false"><code>\pi</code></span> 表示 BFS 树上的 parent 节点。于是伪代码为：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithm-1.webp' | relative_url }}{% raw %}" alt="Graph Algorithm-1" width="363" height="451" loading="lazy" decoding="async">
运行时间：<span class="course-math" data-tex="O(n+m)" data-display="false"><code>O(n+m)</code></span>。第一部分的 for loop 是 <span class="course-math" data-tex="\Theta(V)" data-display="false"><code>\Theta(V)</code></span>。第二部分的 while loop，队列操作的次数是 <span class="course-math" data-tex="O(V)" data-display="false"><code>O(V)</code></span> 的（不是 Big-Theta，因为对于不连通的图，可能有一些顶点不入队），而遍历这些入队的顶点的邻接表需要 <span class="course-math" data-tex="O(V+E)" data-display="false"><code>O(V+E)</code></span>。
我们说这个运行时间 linear in the input size。

还可以输出最短路径。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithm-3.webp' | relative_url }}{% raw %}" alt="Graph Algorithm-3" width="377" height="185" loading="lazy" decoding="async">


### 正确性证明
{: #section-3 }


令 <span class="course-math" data-tex="\delta(s,v)" data-display="false"><code>\delta(s,v)</code></span> 为 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的最短路径长度（边数）。
**Lemma1：** 对每个顶点 <span class="course-math" data-tex="v\in V" data-display="false"><code>v\in V</code></span>，在任意时刻，BFS 算出的 <span class="course-math" data-tex="v.d\geq \delta(s,v)" data-display="false"><code>v.d\geq \delta(s,v)</code></span>。
- 所有节点变成灰色前，<span class="course-math" data-tex="v.d=\infty\geq \delta(s,v)" data-display="false"><code>v.d=\infty\geq \delta(s,v)</code></span>。
- 变灰之后 <span class="course-math" data-tex="v.d" data-display="false"><code>v.d</code></span> 等于某个 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的路径长度，且 <span class="course-math" data-tex="v.d" data-display="false"><code>v.d</code></span> 不再变化。那么，由最短路径的定义 <span class="course-math" data-tex="v.d\geq \delta(s,v)" data-display="false"><code>v.d\geq \delta(s,v)</code></span>。
- 如果永远不变灰，也成立。

**Lemma2：** 若 <span class="course-math" data-tex="v_{i}" data-display="false"><code>v_{i}</code></span> 和 <span class="course-math" data-tex="v_{j}" data-display="false"><code>v_{j}</code></span> 在 BFS 的过程中入队，且 <span class="course-math" data-tex="v_{i}" data-display="false"><code>v_{i}</code></span> 比 <span class="course-math" data-tex="v_{j}" data-display="false"><code>v_{j}</code></span> 先入队，那 <span class="course-math" data-tex="v_{j}" data-display="false"><code>v_{j}</code></span> 入队时，有 <span class="course-math" data-tex="v_{i}.d\leq v_{j}.d" data-display="false"><code>v_{i}.d\leq v_{j}.d</code></span>。下图可以用来说明：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithm-2.webp' | relative_url }}{% raw %}" alt="Graph Algorithm-2" width="317" height="226" loading="lazy" decoding="async">
**Theorem：** BFS 会访问所有可以从 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 出发得到的顶点，且结束时 <span class="course-math" data-tex="v.d=\delta(s,v)" data-display="false"><code>v.d=\delta(s,v)</code></span> 对所有顶点 <span class="course-math" data-tex="v\in V" data-display="false"><code>v\in V</code></span>。
- 反证法。假设存在一些顶点 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 使得 <span class="course-math" data-tex="v.d\neq \delta(s,v)" data-display="false"><code>v.d\neq \delta(s,v)</code></span>。
- 令 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是这些顶点中 <span class="course-math" data-tex="\delta(s,v)" data-display="false"><code>\delta(s,v)</code></span> 最小的那个。
- 那么，由 Lemma 1，有 <span class="course-math" data-tex="v.d&gt;\delta(s,v)" data-display="false"><code>v.d&gt;\delta(s,v)</code></span>.
- 这里 <span class="course-math" data-tex="v\neq s" data-display="false"><code>v\neq s</code></span>，因为 <span class="course-math" data-tex="s.d=0" data-display="false"><code>s.d=0</code></span> 且 <span class="course-math" data-tex="\delta(s,s)=0" data-display="false"><code>\delta(s,s)=0</code></span>。
- 这里 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 可以从 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 出发得到，否则 <span class="course-math" data-tex="\delta(s,v)=\infty" data-display="false"><code>\delta(s,v)=\infty</code></span>。
- 因此，存在一个从 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的长度至少为 <span class="course-math" data-tex="1" data-display="false"><code>1</code></span> 的路径。
- 假设 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的某个 **最短路径** 上，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的上一个节点是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span>。
- 那么有 <span class="course-math" data-tex="\delta(s,v)=\delta(s,u)+1" data-display="false"><code>\delta(s,v)=\delta(s,u)+1</code></span>。
- 这里有 <span class="course-math" data-tex="u.d=\delta(s,u)" data-display="false"><code>u.d=\delta(s,u)</code></span>，因为 <span class="course-math" data-tex="\delta(s,u)&lt;\delta(s,v)" data-display="false"><code>\delta(s,u)&lt;\delta(s,v)</code></span> 且 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是所有 <span class="course-math" data-tex="v.d=\delta(s,v)" data-display="false"><code>v.d=\delta(s,v)</code></span> 的反例中 <span class="course-math" data-tex="\delta(s,v)" data-display="false"><code>\delta(s,v)</code></span> 最小的。
- 于是 <span class="course-math" data-tex="v.d&gt;\delta(s,v)=u.d+1" data-display="false"><code>v.d&gt;\delta(s,v)=u.d+1</code></span>。
- 这是不可能的，因为，当 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 出队的时候：
  - 若 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是白的，则 <span class="course-math" data-tex="v.d=u.d+1" data-display="false"><code>v.d=u.d+1</code></span>。
  - 若 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是黑的，则 <span class="course-math" data-tex="v.d\leq u.d" data-display="false"><code>v.d\leq u.d</code></span>（由 Lemma 2，因为这种情况下 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 先入队）。
  - 若 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是灰的，那么它被某个顶点 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 染灰，且 <span class="course-math" data-tex="w.d\leq u.d" data-display="false"><code>w.d\leq u.d</code></span> （因为 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 先入队）且 <span class="course-math" data-tex="v.d=w.d+1" data-display="false"><code>v.d=w.d+1</code></span>，于是 <span class="course-math" data-tex="v.d=w.d+1\leq u.d+1" data-display="false"><code>v.d=w.d+1\leq u.d+1</code></span>。


## DFS
{: #section-4 }


深度优先搜索（Depth-First Search）：总是往深处探索，直到卡住了就回溯。染色和 BFS 相同。再记录时间戳：<span class="course-math" data-tex="v.d,v.f" data-display="false"><code>v.d,v.f</code></span>，表示刚开始访问某个节点的时间和结束访问这个节点的时间。看伪代码就很容易理解了：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithm-4.webp' | relative_url }}{% raw %}" alt="Graph Algorithm-4" width="664" height="230" loading="lazy" decoding="async">
这会形成一个 DFS 树（森林）。
运行时间：<span class="course-math" data-tex="\Theta(n+m)" data-display="false"><code>\Theta(n+m)</code></span>。
{% endraw %}
