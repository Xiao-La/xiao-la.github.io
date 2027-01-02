---
title: "Graph Algorithms"
course_id: "dsaa"
course_title: "数据结构与算法分析"
section: ""
status: "completed"
created_at: "2026-12-01T16:26:46+08:00"
updated_at: "2027-01-02T15:27:30+08:00"
reference: false
order: 6
layout: "course"
permalink: "/courses/dsaa/graph-algorithms/"
course_page: true
doc_type: "note"
description: "数据结构与算法分析 · Graph Algorithms"
excerpt: "数据结构与算法分析 · Graph Algorithms"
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
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms.webp' | relative_url }}{% raw %}" alt="Graph Algorithms" width="623" height="288" loading="lazy" decoding="async">具体来说可以给每个顶点赋予一个颜色来表示状态：白色表示未访问，灰色表示已访问但还需要处理，黑色表示已访问且不需要处理了。每个顶点有属性 <span class="course-math" data-tex="v.\mathit{colour},v.d,v.\pi" data-display="false"><code>v.\mathit{colour},v.d,v.\pi</code></span>，这里 <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> 表示到 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 的距离，<span class="course-math" data-tex="\pi" data-display="false"><code>\pi</code></span> 表示 BFS 树上的 parent 节点。于是伪代码为：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{BFS}{$G, s$}
    \For{each vertex $u \in V \setminus \{s\}$}
      \State $u.\mathit{colour} = \textsc{white}$
      \State $u.d = \infty$
      \State $u.\pi = \textsc{nil}$
    \EndFor
    \State $s.\mathit{colour} = \textsc{gray}$
    \State $s.d = 0$
    \State $s.\pi = \textsc{nil}$
    \State $Q = \varnothing$
    \State \Call{Enqueue}{$Q, s$}
    \While{$Q \ne \varnothing$}
      \State $u =$ \Call{Dequeue}{$Q$}
      \For{each $v \in \mathit{Adj}[u]$}
        \If{$v.\mathit{colour} == \textsc{white}$}
          \State $v.\mathit{colour} = \textsc{gray}$
          \State $v.d = u.d + 1$
          \State $v.\pi = u$
          \State \Call{Enqueue}{$Q, v$}
        \EndIf
      \EndFor
      \State $u.\mathit{colour} = \textsc{black}$
    \EndWhile
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
运行时间：<span class="course-math" data-tex="O(n+m)" data-display="false"><code>O(n+m)</code></span>。第一部分的 for loop 是 <span class="course-math" data-tex="\Theta(V)" data-display="false"><code>\Theta(V)</code></span>。第二部分的 while loop，队列操作的次数是 <span class="course-math" data-tex="O(V)" data-display="false"><code>O(V)</code></span> 的（不是 Big-Theta，因为对于不连通的图，可能有一些顶点不入队），而遍历这些入队的顶点的邻接表需要 <span class="course-math" data-tex="O(V+E)" data-display="false"><code>O(V+E)</code></span>。
我们说这个运行时间 linear in the input size。

还可以输出最短路径。
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Print-Path}{$G, s, v$}
    \If{$v == s$}
      \State print $s$
    \ElsIf{$v.\pi == \textsc{nil}$}
      \State print “no path from” $s$ “to” $v$ “exists”
    \Else
      \State \Call{Print-Path}{$G, s, v.\pi$}
      \State print $v$
    \EndIf
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>


### 正确性证明
{: #section-3 }


令 <span class="course-math" data-tex="\delta(s,v)" data-display="false"><code>\delta(s,v)</code></span> 为 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的最短路径长度（边数）。
**Lemma1：** 对每个顶点 <span class="course-math" data-tex="v\in V" data-display="false"><code>v\in V</code></span>，在任意时刻，BFS 算出的 <span class="course-math" data-tex="v.d\geq \delta(s,v)" data-display="false"><code>v.d\geq \delta(s,v)</code></span>。
- 所有节点变成灰色前，<span class="course-math" data-tex="v.d=\infty\geq \delta(s,v)" data-display="false"><code>v.d=\infty\geq \delta(s,v)</code></span>。
- 变灰之后 <span class="course-math" data-tex="v.d" data-display="false"><code>v.d</code></span> 等于某个 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的路径长度，且 <span class="course-math" data-tex="v.d" data-display="false"><code>v.d</code></span> 不再变化。那么，由最短路径的定义 <span class="course-math" data-tex="v.d\geq \delta(s,v)" data-display="false"><code>v.d\geq \delta(s,v)</code></span>。
- 如果永远不变灰，也成立。

**Lemma2：** 若 <span class="course-math" data-tex="v_{i}" data-display="false"><code>v_{i}</code></span> 和 <span class="course-math" data-tex="v_{j}" data-display="false"><code>v_{j}</code></span> 在 BFS 的过程中入队，且 <span class="course-math" data-tex="v_{i}" data-display="false"><code>v_{i}</code></span> 比 <span class="course-math" data-tex="v_{j}" data-display="false"><code>v_{j}</code></span> 先入队，那 <span class="course-math" data-tex="v_{j}" data-display="false"><code>v_{j}</code></span> 入队时，有 <span class="course-math" data-tex="v_{i}.d\leq v_{j}.d" data-display="false"><code>v_{i}.d\leq v_{j}.d</code></span>。下图可以用来说明：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-2.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-2" width="317" height="226" loading="lazy" decoding="async">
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
  - 若 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是灰的，那么它被某个顶点 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 染灰，且 <span class="course-math" data-tex="w.d\leq u.d" data-display="false"><code>w.d\leq u.d</code></span>（因为 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 先入队）且 <span class="course-math" data-tex="v.d=w.d+1" data-display="false"><code>v.d=w.d+1</code></span>，于是 <span class="course-math" data-tex="v.d=w.d+1\leq u.d+1" data-display="false"><code>v.d=w.d+1\leq u.d+1</code></span>。


## DFS
{: #section-4 }


深度优先搜索（Depth-First Search）：总是往深处探索，直到卡住了就回溯。染色和 BFS 相同。再记录时间戳：<span class="course-math" data-tex="v.d,v.f" data-display="false"><code>v.d,v.f</code></span>，表示刚开始访问某个节点的时间和结束访问这个节点的时间。看伪代码就很容易理解了：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{DFS}{$G$}
    \For{each vertex $u \in V$}
      \State $u.\mathit{colour} = \textsc{white}$
      \State $u.\pi = \textsc{nil}$
    \EndFor
    \State $\mathit{time} = 0$
    \For{each vertex $u \in V$}
      \If{$u.\mathit{colour} == \textsc{white}$}
        \State \Call{DFS-Visit}{$G, u$}
      \EndIf
    \EndFor
  \EndProcedure
  \Procedure{DFS-Visit}{$G, u$}
    \State $\mathit{time} = \mathit{time} + 1$
    \State $u.d = \mathit{time}$
    \State $u.\mathit{colour} = \textsc{gray}$
    \For{each $v \in \mathit{Adj}[u]$}
      \If{$v.\mathit{colour} == \textsc{white}$}
        \State $v.\pi = u$
        \State \Call{DFS-Visit}{$G, v$}
      \EndIf
    \EndFor
    \State $u.\mathit{colour} = \textsc{black}$
    \State $\mathit{time} = \mathit{time} + 1$
    \State $u.f = \mathit{time}$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
这会形成一个 DFS 树（森林）。
运行时间：<span class="course-math" data-tex="\Theta(n+m)" data-display="false"><code>\Theta(n+m)</code></span>。

**DFS 的性质：**

**括号结构（Parenthesis structure）**
- 如果在 DFS-Visit(<span class="course-math" data-tex="u" data-display="false"><code>u</code></span>) 进行时调用了 DFS-Visit(<span class="course-math" data-tex="v" data-display="false"><code>v</code></span>)，那么 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的后代，且有

<span class="course-math course-math-display" data-tex="u.d&lt;v.d&lt;v.f&lt;u.f" data-display="true"><code>u.d&lt;v.d&lt;v.f&lt;u.f</code></span>
- 如果 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 和 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 交换也成立。
- 否则，<span class="course-math" data-tex="[u.d,u.f]" data-display="false"><code>[u.d,u.f]</code></span> 和 <span class="course-math" data-tex="[v.d,v.f]" data-display="false"><code>[v.d,v.f]</code></span> 无交，它们互不是后代。
- 直观理解就是这相当于栈的入栈和出栈时间。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-5.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-5" width="207" height="248" loading="lazy" decoding="async">
**White-path theorem**
- <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 在 DFS 树中是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的后代 <span class="course-math" data-tex="\Leftrightarrow" data-display="false"><code>\Leftrightarrow</code></span> 在 <span class="course-math" data-tex="u.d" data-display="false"><code>u.d</code></span> 这个时刻，<span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 存在一个顶点都是白色的路径。
- <span class="course-math" data-tex="\Rightarrow" data-display="false"><code>\Rightarrow</code></span>：如果 <span class="course-math" data-tex="u=v" data-display="false"><code>u=v</code></span>，那么显然成立，因为此时 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 是白色的，路径只包含这一个顶点。如果 <span class="course-math" data-tex="u\neq v" data-display="false"><code>u\neq v</code></span>，那么 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是真后代，<span class="course-math" data-tex="u.d&lt;v.d" data-display="false"><code>u.d&lt;v.d</code></span>，因此 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 此时是白色的。这对所有的 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的后代都成立，因此有一个白色的路径。
- <span class="course-math" data-tex="\Leftarrow" data-display="false"><code>\Leftarrow</code></span>：反证法。如果有一个 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的白色的路径，假设 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是路径上**第一个不是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的后代的顶点**（如果不是，就考虑那个第一个顶点）。考虑路径上 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的前驱 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span>，那么 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的后代。于是 <span class="course-math" data-tex="w.f\leq u.f" data-display="false"><code>w.f\leq u.f</code></span>。<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 在 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 之后，<span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 结束之前被访问，所以 <span class="course-math" data-tex="u.d&lt;v.d&lt;w.f\leq u.f" data-display="false"><code>u.d&lt;v.d&lt;w.f\leq u.f</code></span>。于是，括号结构给出，唯一的可能是 <span class="course-math" data-tex="u.d&lt;v.d&lt;v.f&lt;u.f" data-display="false"><code>u.d&lt;v.d&lt;v.f&lt;u.f</code></span>，也就是说 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的后代，矛盾。


### 用 DFS 对边进行分类
{: #section-5 }


对于有向图：
1. Tree edges：DFS 树里有的边。判定条件：边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 被发现时，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是白色的。
2. Back edges：DFS 树中一个顶点指向它的祖先的边。判定条件：边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 被发现时，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是灰色的。
3. Forward edges：DFS 树中一个顶点指向它的后代的非树边。判定条件：边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 被发现时，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是黑色的，且更晚被访问到：<span class="course-math" data-tex="u.d&lt;v.d" data-display="false"><code>u.d&lt;v.d</code></span>。
4. Cross edges：其他边。判定条件：边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 被发现时，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是黑色的，且更早被访问到：<span class="course-math" data-tex="u.d&gt;v.d" data-display="false"><code>u.d&gt;v.d</code></span>。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-6.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-6" width="376" height="279" loading="lazy" decoding="async">
**定理：** 对于无向图，每条边要么是 tree edge，要么是 back edge。
- 若 <span class="course-math" data-tex="\{ u,v \}" data-display="false"><code>\{ u,v \}</code></span> 是一个边，不失一般性，设 <span class="course-math" data-tex="u.d&lt;v.d" data-display="false"><code>u.d&lt;v.d</code></span>。
- 那么 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 肯定比 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 结束得更早。
- 如果这条边是从 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的方向发现的，那就变成树边。
- 如果是反过来发现的，就是 back edge，因为 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 此时是灰色的（访问到但还没有结束）。


### 用 DFS 判环
{: #section-6 }


可以用 DFS 判定一个图是否是无环图（Acyclic Graph）。
定理：一个图有环（cycle），当且仅当 DFS 发现至少一个 back edge。
- <span class="course-math" data-tex="\Leftarrow" data-display="false"><code>\Leftarrow</code></span>：若有 back edge <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span>，那么 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的祖先，于是图中有一个全由树边组成的 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 到 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的路径，加上 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 就形成了环。
- <span class="course-math" data-tex="\Rightarrow" data-display="false"><code>\Rightarrow</code></span>：有环，设 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是环中第一个被访问的顶点，且环上有边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span>，于是在时刻 <span class="course-math" data-tex="v.d" data-display="false"><code>v.d</code></span>，存在一个 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 到 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的白色路径。由 white-path theorem，<span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 是 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的后代，于是 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 是一个 back edge。


### 用 DFS 做拓扑排序
{: #section-7 }


对于一个有向无环图（Directed Acyclic Graph, DAG），拓扑排序（topological sort）是一个所有顶点的 linear ordering，使得对于所有边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span>，<span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 都出现在 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 之前。（如果把所有顶点水平排列，那么边都是从左指向右的）

DFS 结束的顺序，反过来就是拓扑序：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Topological-Sort}{$G$}
    \State call \Call{DFS}{$G$} to compute finishing times $v.f$ for each vertex $v$
    \State as each vertex is finished, insert it onto the front of a linked list
    \Return the linked list of vertices
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
这需要证明：<span class="course-math" data-tex="v.f&lt;u.f" data-display="false"><code>v.f&lt;u.f</code></span> 对每一条边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span>。
- 对于 DFS 中被发现的边 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span>，当它被发现时，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 不会是灰色的，否则 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的祖先且 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 是 back edge，这就不是一个有向无环图了。
- 如果 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是白的，它就会变成 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的后代，于是根据括号性质，有 <span class="course-math" data-tex="v.f&lt;u.f" data-display="false"><code>v.f&lt;u.f</code></span>。
- 如果 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 是黑的，它就已经结束了，<span class="course-math" data-tex="v.f" data-display="false"><code>v.f</code></span> 在此刻之前就被设置了，而 <span class="course-math" data-tex="u.f" data-display="false"><code>u.f</code></span> 会在之后才被设置，所以 <span class="course-math" data-tex="v.f&lt;u.f" data-display="false"><code>v.f&lt;u.f</code></span>。


### 用 DFS 求 SCCs
{: #section-8 }


（对于有向图）
**强连通图（Strongly Connected Graph）**：任意两个顶点都可以互相到达。
**强连通分量（Strongly connected components, SCCs）**：一些极大的顶点的子集，子集内部的顶点可以互相到达。

很多有向图算法，会在 SCCs 上求解，再合并。

注意到 <span class="course-math" data-tex="G ^{\top}" data-display="false"><code>G ^{\top}</code></span>（把所有边逆转）和 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 具有相同的 SCC。在 <span class="course-math" data-tex="\Theta(n+m)" data-display="false"><code>\Theta(n+m)</code></span> 的时间内就可以得到 <span class="course-math" data-tex="G ^{\top}" data-display="false"><code>G ^{\top}</code></span>。于是有这样一个 SCCs 算法：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Strongly-Connected-Components}{$G$}
    \State call \Call{DFS}{$G$} to compute finishing times $v.f$ for each vertex $v$
    \State compute $G^{\top}$
    \State call \Call{DFS}{$G^{\top}$}, but in the main loop of DFS, consider the vertices in order of decreasing $u.f$ (as computed in line 1)
    \State output the vertices of each tree in the depth-first forest formed in line 3 as a separate SCC
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
也就是说，先跑一遍 DFS，再从结束时间 <span class="course-math" data-tex="f" data-display="false"><code>f</code></span> 最大到最小的节点为顺序，在反图上再跑一遍，形成的 DFS 森林，每一棵树就是一个 SCC。

**证明：**

从左到右把第一遍产生的 DFS 树画出来：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-9.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-9" width="400" height="166" loading="lazy" decoding="async">
树之间的边只能从右到左，否则在 DFS 的时候就会合并成同一个树。

**找到第一个 SCC。**
第二遍 DFS 从最后一棵树 <span class="course-math" data-tex="T_{l}" data-display="false"><code>T_{l}</code></span> 的根 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 开始；找出的第一个 SCC，就是包含 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 的 SCC，记为 <span class="course-math" data-tex="C" data-display="false"><code>C</code></span>。
我们发现，<span class="course-math" data-tex="C" data-display="false"><code>C</code></span> 就是 <span class="course-math" data-tex="G ^{\top}" data-display="false"><code>G ^{\top}</code></span> 中从 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 出发可以到达的所有顶点 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的集合。
这是因为，在 <span class="course-math" data-tex="G ^{\top}" data-display="false"><code>G ^{\top}</code></span> 中从 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 出发的 DFS 不会离开 <span class="course-math" data-tex="T_{l}" data-display="false"><code>T_{l}</code></span>，因此 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 在 <span class="course-math" data-tex="T_{l}" data-display="false"><code>T_{l}</code></span> 中，于是在 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 中，<span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 可以到达 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>。另一方面，由于 <span class="course-math" data-tex="G ^{\top}" data-display="false"><code>G ^{\top}</code></span> 中 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 到达 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span>，我们知道在 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 中 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 也可以到达 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span>。也就是说，<span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 与 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 相互连通。

**删掉第一个 SCC。**
<span class="course-math" data-tex="C" data-display="false"><code>C</code></span> 是一个 <span class="course-math" data-tex="T_{l}" data-display="false"><code>T_{l}</code></span> 的连通的部分，因此删掉它后，<span class="course-math" data-tex="T_{l}" data-display="false"><code>T_{l}</code></span> 会剩下一些子树：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-10.png' | relative_url }}{% raw %}" alt="Graph Algorithms-10" width="347" height="275" loading="lazy" decoding="async">我们发现，剩下的部分，也就是 <span class="course-math" data-tex="T_{1},T_{2}, \dots, T_{l-1}" data-display="false"><code>T_{1},T_{2}, \dots, T_{l-1}</code></span> 加上那些剩下的子树，恰好是 <span class="course-math" data-tex="G-C" data-display="false"><code>G-C</code></span> 这个图的 DFS 森林，而且最重要的是：对 <span class="course-math" data-tex="G" data-display="false"><code>G</code></span> 进行 DFS 的时间戳可以直接视为对 <span class="course-math" data-tex="G-C" data-display="false"><code>G-C</code></span> 进行 DFS 的时间戳（相对顺序不变）！于是可以不断重复这个过程找下一个 SCC。

**通过对 SCC 个数的数学归纳法证明。**
Base Case: 只有一个 SCC，那上面我们证明了它可以正确找到。
I.H.: 假设算法对 <span class="course-math" data-tex="k-1" data-display="false"><code>k-1</code></span> 个 SCCs 的图正确。
I.S.: 那么对于 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 个 SCCs 的图，我们先找到它的第一个 SCC，记为 <span class="course-math" data-tex="C" data-display="false"><code>C</code></span>，那么 <span class="course-math" data-tex="G-C" data-display="false"><code>G-C</code></span> 就是 <span class="course-math" data-tex="k-1" data-display="false"><code>k-1</code></span> 个 SCCs 的图，根据 I.H.，对 <span class="course-math" data-tex="G-C" data-display="false"><code>G-C</code></span> 使用这个算法可以正确地找到这些 SCCs！于是对 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 个 SCCs 的图也正确。


## 最小生成树（MST）
{: #section-9 }


一个图的 生成树（spanning tree）是让所有顶点连通且无环的子图。
要找最小生成树（minimum(-weight) spanning tree），用的是贪心算法，即不断加边，直到形成一个生成树。这如果要是正确的，那么每一步选择的边都应该是 “safe choice”，即选了之后的边集被包含在某个 MST 中。有了这样的 “safe edge”，就有了下面的算法，可以用 loop invariant 来证明正确性。

<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Generic-MST}{$G, w$}
    \State $A = \varnothing$
    \While{$A$ does not form a spanning tree}
      \State find an edge $(u, v)$ that is safe for $A$
      \State $A = A \cup \{(u, v)\}$
    \EndWhile
    \State \Return $A$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-11.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-11" width="554" height="196" loading="lazy" decoding="async">
定义割（cut）：一个 <span class="course-math" data-tex="V" data-display="false"><code>V</code></span> 的划分 <span class="course-math" data-tex="(S,V \setminus S)" data-display="false"><code>(S,V \setminus S)</code></span>.
- 如果一条边（edge）恰好有一个端点（endpoint）位于 S 中，则称该边**横跨（crosses）** 该割（cut）。
- 如果边集 A 中没有任何边横跨某个割，则称该割**尊重（respects）** 边集 A。
- 如果一条边在所有满足某种性质的边中权重（weight）最小（例如，在所有横跨该割的边中），则称该边为**轻边（light edge）**。

那么，什么样的边是 safe choice？**定理：** 对于当前选中的部分 MST <span class="course-math" data-tex="A" data-display="false"><code>A</code></span> 和一个尊重 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span> 的割，加一条最小权重的 **横跨边** 是 safe choice。证明：
- 设这里的割是 <span class="course-math" data-tex="(S,V\setminus S)" data-display="false"><code>(S,V\setminus S)</code></span>，加的边是 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span>，它是横跨这个割的轻边。设 <span class="course-math" data-tex="A\subseteq T" data-display="false"><code>A\subseteq T</code></span>，<span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 是一个 MST。
- 如果 <span class="course-math" data-tex="(u,v)\in T" data-display="false"><code>(u,v)\in T</code></span>，显然成立。
- 如果 <span class="course-math" data-tex="(u,v)\notin T" data-display="false"><code>(u,v)\notin T</code></span>：由于 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 是一个生成树，那么它里面有 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的路径 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span>。把 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 加到 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中，就会形成一个环。
- 由于 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 和 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 在割的两边，那么在 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 上，至少会有一个边 <span class="course-math" data-tex="(x,y)" data-display="false"><code>(x,y)</code></span> 横跨这个割。这个边 <span class="course-math" data-tex="(x,y)" data-display="false"><code>(x,y)</code></span> 不在 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span> 里，因为这个割尊重 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span>。
- 由于在 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 中，<span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的路径是唯一的，删掉 <span class="course-math" data-tex="(x,y)" data-display="false"><code>(x,y)</code></span> 会把 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 断成两半，加回 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 就会重新连起两半，所以会形成一个新的生成树 <span class="course-math" data-tex="T&#x27;=T- \{ (x,y) \} \cup \{ (u,v) \}" data-display="false"><code>T&#x27;=T- \{ (x,y) \} \cup \{ (u,v) \}</code></span>。
- 这里 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 是横跨的轻边，所以 <span class="course-math" data-tex="w(u,v)\leq w(x,y)" data-display="false"><code>w(u,v)\leq w(x,y)</code></span>。于是 <span class="course-math" data-tex="w(T&#x27;)\leq w(T)" data-display="false"><code>w(T&#x27;)\leq w(T)</code></span>，因此 <span class="course-math" data-tex="T&#x27;" data-display="false"><code>T&#x27;</code></span> 一定是个 MST。于是加 <span class="course-math" data-tex="(u,v)" data-display="false"><code>(u,v)</code></span> 是 safe choice：加了它之后，<span class="course-math" data-tex="A" data-display="false"><code>A</code></span> 仍然被包含在某个 MST 中。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-12.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-12" width="252" height="235" loading="lazy" decoding="async">
上面加边的过程中，会形成一个森林 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span>，任选一个树 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span>，那么横跨 <span class="course-math" data-tex="(T,V\setminus T)" data-display="false"><code>(T,V\setminus T)</code></span> 的轻边就是一个 safe choice。于是只要不断选可以连接孤立的树的轻边即可（把边从小到大排序，如果是可以连接孤立的树的边，就加进去），这就是 Kruskal's Algorithm。
我们需要并查集（Union-Find Set）来判定一条边是否连接了孤立的树：一种支持查找所在集合 Find-Set(u) 以及合并两个集合 Union(u,v) 操作的数据结构。
两种 naive 的实现：
**Linked lists: Find-Set: <span class="course-math" data-tex="O(1)" data-display="false"><code>O(1)</code></span>; Union: <span class="course-math" data-tex="O(n)" data-display="false"><code>O(n)</code></span>** **Disjoint-set Forest: Find-Set: <span class="course-math" data-tex="O(n)" data-display="false"><code>O(n)</code></span>; Union: <span class="course-math" data-tex="O(1)" data-display="false"><code>O(1)</code></span>**
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-13.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-13" width="968" height="294" loading="lazy" decoding="async">按秩合并和路径压缩可以用来加速这个 disjoint-set forest：<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-14.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-14" width="664" height="168" loading="lazy" decoding="async">时间复杂度：<span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 个操作，<span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 个元素，运行时间 <span class="course-math" data-tex="O(m \alpha(n))=O(m\log n)" data-display="false"><code>O(m \alpha(n))=O(m\log n)</code></span>。这里 <span class="course-math" data-tex="\alpha(n)" data-display="false"><code>\alpha(n)</code></span> 增长很慢，实践中可以认为是常数。

<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Kruskal}{$G, w$}
    \State $A = \varnothing$
    \ForAll{vertex $v \in V$}
      \State make a set $\{v\}$
    \EndFor
    \State sort the edges of $E$ in nondecreasing order by weight $w$
    \For{each edge $(u, v)$ in this order}
      \If{\Call{Find-Set}{$u$} $\ne$ \Call{Find-Set}{$v$}}
        \State $A = A \cup \{(u, v)\}$
        \State \Call{Union}{$u, v$}
      \EndIf
    \EndFor
    \State \Return $A$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

运行时间：<span class="course-math" data-tex="O(e\log e)" data-display="false"><code>O(e\log e)</code></span>。由于 <span class="course-math" data-tex="e\leq v ^{2}" data-display="false"><code>e\leq v ^{2}</code></span>，有 <span class="course-math" data-tex="\log e\leq2\log v" data-display="false"><code>\log e\leq2\log v</code></span>，于是 运行时间也可以写成 <span class="course-math" data-tex="O(e\log v)" data-display="false"><code>O(e\log v)</code></span>。

另一种 safe choice，就是只种一棵树 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span>，然后不断加 <span class="course-math" data-tex="(V_{A},V\setminus V_{A})" data-display="false"><code>(V_{A},V\setminus V_{A})</code></span> 的轻边（恰有一个顶点在 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span> 中的边里，权重最小的，这个可以用堆/优先队列维护）。这就是 Prim's Algorithm。

<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Prim}{$G, w, r$}
    \ForAll{vertex $u \in V$}
      \State $u.\mathit{key} = \infty$
      \State $u.\pi = \textsc{nil}$
    \EndFor
    \State $r.\mathit{key} = 0$
    \State $Q = V$
    \State \Call{Build-Min-Heap}{$Q$}
    \While{$Q \ne \varnothing$}
      \State $u =$ \Call{Extract-Min}{$Q$}
      \ForAll{vertex $v \in \mathrm{Adj}[u]$}
        \If{$v \in Q$ and $w(u, v) &lt; v.\mathit{key}$}
          \State $v.\pi = u$
          \State \Call{Decrease-Key}{$Q, v, w(u, v)$}
        \EndIf
      \EndFor
    \EndWhile
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

运行时间：<span class="course-math" data-tex="O(e\log v)" data-display="false"><code>O(e\log v)</code></span>。


## 最短路径（Shortest paths）
{: #section-10 }


若边权非负，那么最短路径问题有最优子结构：一个 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的最短路径由 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 到 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 和 <span class="course-math" data-tex="w" data-display="false"><code>w</code></span> 到 <span class="course-math" data-tex="v" data-display="false"><code>v</code></span> 的最短路径组成。
最短路径问题分为这几类：
**Single-source shortest paths problem (SSSP)**
**Single-destination shortest paths problem (SDSP)**
**Single-pair shortest-paths problem (SPSP)**
**All-pairs shortest paths problem (APSP)**
对于 SSSP，有 Dijkstra's Algorithm：

<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Dijkstra}{$G, w, s$}
    \State Initialise $d$ and $\pi$ in the usual way.
    \State $S = \varnothing$
    \State $Q = V$
    \While{$Q \ne \varnothing$}
      \State $u =$ \Call{Extract-Min}{$Q$}
      \State $S = S \cup \{u\}$
      \ForAll{vertex $v \in \mathit{Adj}[u]$}
        \If{$v.d &gt; u.d + w(u, v)$}
          \State $v.d = u.d + w(u, v)$
          \State $v.\pi = u$
          \State \Call{Decrease-Key}{$Q, v, v.d$}
        \EndIf
      \EndFor
    \EndWhile
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

这里维护距离的估计 <span class="course-math" data-tex="v.d" data-display="false"><code>v.d</code></span>，它不小于实际的最短距离。用 Prim's Algorithm 的想法，每次都贪心地加 <span class="course-math" data-tex="V\setminus S" data-display="false"><code>V\setminus S</code></span> 中最近的顶点到 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 中，然后用它来更新相邻的顶点。
正确性证明：
- 就是要证明当 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 被加到 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 中时，<span class="course-math" data-tex="u.d=\delta(s,u)" data-display="false"><code>u.d=\delta(s,u)</code></span>，其中 <span class="course-math" data-tex="\delta(s,u)" data-display="false"><code>\delta(s,u)</code></span> 是 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的实际最短路径长度。
- 用反证法。假设 <span class="course-math" data-tex="u\neq s" data-display="false"><code>u\neq s</code></span> 是所有反例中第一个被加到 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 中的，即 <span class="course-math" data-tex="u.d\neq \delta(s,u)" data-display="false"><code>u.d\neq \delta(s,u)</code></span>。
- 考虑 <span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的一条最短路 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span>，令 <span class="course-math" data-tex="y" data-display="false"><code>y</code></span> 是 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 上第一个在 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 之外的顶点，令 <span class="course-math" data-tex="x\in S" data-display="false"><code>x\in S</code></span> 为 <span class="course-math" data-tex="y" data-display="false"><code>y</code></span> 的前驱。
- 我们有 <span class="course-math" data-tex="x.d=\delta(s,x)" data-display="false"><code>x.d=\delta(s,x)</code></span>，而且 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 加到 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> 中时，<span class="course-math" data-tex="y.d" data-display="false"><code>y.d</code></span> 被设为了 <span class="course-math" data-tex="x.d+w(x,y)=\delta(s,y)" data-display="false"><code>x.d+w(x,y)=\delta(s,y)</code></span>（因为 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 是一条最短的路径，由于最优子结构，<span class="course-math" data-tex="s" data-display="false"><code>s</code></span> 到 <span class="course-math" data-tex="y" data-display="false"><code>y</code></span> 的这个路径也是最短的）
- 那么从 <span class="course-math" data-tex="y" data-display="false"><code>y</code></span> 到 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 的路径 <span class="course-math" data-tex="p_{2}" data-display="false"><code>p_{2}</code></span> 的距离非负，因此 <span class="course-math" data-tex="y.d =\delta(s,y)\leq \delta(s,u)\leq u.d" data-display="false"><code>y.d =\delta(s,y)\leq \delta(s,u)\leq u.d</code></span>。
- 由于 <span class="course-math" data-tex="u" data-display="false"><code>u</code></span> 在 <span class="course-math" data-tex="y" data-display="false"><code>y</code></span> 之前加入 <span class="course-math" data-tex="S" data-display="false"><code>S</code></span>，有 <span class="course-math" data-tex="u.d\leq y.d" data-display="false"><code>u.d\leq y.d</code></span>。因此 <span class="course-math" data-tex="u.d=y.d" data-display="false"><code>u.d=y.d</code></span>。于是 <span class="course-math" data-tex="u.d=\delta(s,u)" data-display="false"><code>u.d=\delta(s,u)</code></span>，矛盾。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Graph%20Algorithms-15.webp' | relative_url }}{% raw %}" alt="Graph Algorithms-15" width="400" height="194" loading="lazy" decoding="async">运行时间：<span class="course-math" data-tex="O((v+e)\log v)" data-display="false"><code>O((v+e)\log v)</code></span>。如果所有顶点都可达，那么 <span class="course-math" data-tex="v\leq e+1" data-display="false"><code>v\leq e+1</code></span>，可以写成 <span class="course-math" data-tex="O(e\log v)" data-display="false"><code>O(e\log v)</code></span>。
{% endraw %}
