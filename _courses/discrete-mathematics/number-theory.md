---
title: "Number Theory - 数论"
course_id: "discrete-mathematics"
course_title: "离散数学"
section: ""
status: "completed"
created_at: "2026-10-12T15:33:52+08:00"
updated_at: "2026-12-09T17:09:28+08:00"
reference: false
order: 4
layout: "course"
permalink: "/courses/discrete-mathematics/number-theory/"
course_page: true
doc_type: "note"
description: "离散数学 · Number Theory - 数论"
excerpt: "离散数学 · Number Theory - 数论"
---

{% raw %}
以下讨论整数；标准除法的除数、同余的模数取正整数。


## 整除与同余
{: #section-1 }


**整除（Divisibility）。** 若 <span class="course-math" data-tex="a\neq 0" data-display="false"><code>a\neq 0</code></span> 且 <span class="course-math" data-tex="b=ak" data-display="false"><code>b=ak</code></span>，则称 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 整除 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span>，记作 <span class="course-math" data-tex="a\mid b" data-display="false"><code>a\mid b</code></span>。

<span class="course-math" data-tex="1" data-display="false"><code>1</code></span> 到 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 中能被 <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> 整除的数一共有 <span class="course-math" data-tex="\lfloor n / d \rfloor" data-display="false"><code>\lfloor n / d \rfloor</code></span> 个。（<span class="course-math" data-tex="0&lt;kd\leq{}n" data-display="false"><code>0&lt;kd\leq{}n</code></span>）。

性质：
- <span class="course-math" data-tex="a\mid b,a\mid c\to{}a\mid (b+c)" data-display="false"><code>a\mid b,a\mid c\to{}a\mid (b+c)</code></span>
- <span class="course-math" data-tex="a\mid b\to a\mid bc" data-display="false"><code>a\mid b\to a\mid bc</code></span>
- <span class="course-math" data-tex="a\mid b,b\mid c\to{}a\mid c" data-display="false"><code>a\mid b,b\mid c\to{}a\mid c</code></span>

结合这些性质，推出：
<span class="course-math course-math-display" data-tex="a\mid b,a\mid c\to{}a\mid mb+nc" data-display="true"><code>a\mid b,a\mid c\to{}a\mid mb+nc</code></span>
（整除两个数，那么也整除它们的线性组合）

标准除法：对 <span class="course-math" data-tex="a,d" data-display="false"><code>a,d</code></span>，存在唯一的 <span class="course-math" data-tex="q,r" data-display="false"><code>q,r</code></span> 其中 <span class="course-math" data-tex="0\leq{}r&lt;d" data-display="false"><code>0\leq{}r&lt;d</code></span>，使得 <span class="course-math" data-tex="a=dq+r" data-display="false"><code>a=dq+r</code></span>。<span class="course-math" data-tex="d" data-display="false"><code>d</code></span> 是除数（divisor），<span class="course-math" data-tex="q" data-display="false"><code>q</code></span> 是商（quotient），<span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 是被除数（dividend），<span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 是余数（remainder）。
- 记 <span class="course-math" data-tex="q=a \,\mathrm{ div}\,d" data-display="false"><code>q=a \,\mathrm{ div}\,d</code></span>，<span class="course-math" data-tex="r=a\bmod d" data-display="false"><code>r=a\bmod d</code></span>

同余（Congruent）：若 <span class="course-math" data-tex="m \mid a-b" data-display="false"><code>m \mid a-b</code></span>，那么 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 与 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 模（modulo） <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 同余，记作
<span class="course-math course-math-display" data-tex="a\equiv{}b\pmod{m}" data-display="true"><code>a\equiv{}b\pmod{m}</code></span>
这里 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 叫做模数（modulus）。
由定义：
<span class="course-math course-math-display" data-tex="a\equiv{}b\pmod{m}\Leftrightarrow{} \exists k,a=b+km" data-display="true"><code>a\equiv{}b\pmod{m}\Leftrightarrow{} \exists k,a=b+km</code></span>
也可证：
<span class="course-math course-math-display" data-tex="a\equiv{}b\pmod{m}\Leftrightarrow{} a\bmod m=b\bmod m" data-display="true"><code>a\equiv{}b\pmod{m}\Leftrightarrow{} a\bmod m=b\bmod m</code></span>
若 <span class="course-math" data-tex="a\equiv{}b \pmod{m}" data-display="false"><code>a\equiv{}b \pmod{m}</code></span> 和 <span class="course-math" data-tex="c\equiv{}d \pmod{m}" data-display="false"><code>c\equiv{}d \pmod{m}</code></span>，那么有
<span class="course-math course-math-display" data-tex="a+c\equiv{}b+d \pmod{m}" data-display="true"><code>a+c\equiv{}b+d \pmod{m}</code></span>
<span class="course-math course-math-display" data-tex="ac\equiv{}bd\pmod{m}" data-display="true"><code>ac\equiv{}bd\pmod{m}</code></span>

推论：若 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 是一个正整数，则
<span class="course-math course-math-display" data-tex="(a+b)\bmod m=((a\bmod m)+(b\bmod m))\bmod m" data-display="true"><code>(a+b)\bmod m=((a\bmod m)+(b\bmod m))\bmod m</code></span>
<span class="course-math course-math-display" data-tex="ab\bmod m = ((a\bmod m)(b\bmod m))\bmod m" data-display="true"><code>ab\bmod m = ((a\bmod m)(b\bmod m))\bmod m</code></span>

## 整数的表示
{: #section-2 }


常用这些进制：Decimal (base 10), Binary (base 2), Octal (base 8), Hexadecimal (base 16)。
令 <span class="course-math" data-tex="b&gt;1" data-display="false"><code>b&gt;1</code></span> 是一个整数。那么 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 的 base-<span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 展开就是
<span class="course-math course-math-display" data-tex="n=\sum _{i=0}^{k} a_{i}b^{i}" data-display="true"><code>n=\sum _{i=0}^{k} a_{i}b^{i}</code></span>
这里整数 <span class="course-math" data-tex="0\leq a_{i}&lt;b" data-display="false"><code>0\leq a_{i}&lt;b</code></span>，那么可以写成
<span class="course-math course-math-display" data-tex="n=(a_{k}a_{k-1}\dots a_{0})_{b}" data-display="true"><code>n=(a_{k}a_{k-1}\dots a_{0})_{b}</code></span>
- 从其他进制转 <span class="course-math" data-tex="10" data-display="false"><code>10</code></span> 进制，只需根据定义计算即可。
- 在 <span class="course-math" data-tex="2,8,16" data-display="false"><code>2,8,16</code></span> 进制内互转，只需要 grouping：

<span class="course-math course-math-display" data-tex="\begin{aligned}&#10;&amp;(101011111)_{2}=(\underline{101}\,\overline{011}\,\underline{111})_{2}=(537)_{8} \\&#10;&amp;(7016)_{8}=(\underline{111}\,\overline{000}\,\underline{001}\,\overline{110})_{2}=(\underline{1110}\,\overline{0000}\,\underline{1110})_{2}=(E0E)_{16}&#10;\end{aligned}" data-display="true"><code>\begin{aligned}&#10;&amp;(101011111)_{2}=(\underline{101}\,\overline{011}\,\underline{111})_{2}=(537)_{8} \\&#10;&amp;(7016)_{8}=(\underline{111}\,\overline{000}\,\underline{001}\,\overline{110})_{2}=(\underline{1110}\,\overline{0000}\,\underline{1110})_{2}=(E0E)_{16}&#10;\end{aligned}</code></span>
由于：
<span class="course-math course-math-display" data-tex="\begin{aligned}&#10;n&amp;=a_{k}b^{k}+a_{k-1}b^{k-1}+\dots+a_{2}b^{2}+a_{1}b+a_{0} \\&#10;&amp;=b(a_{k}b^{k-1}+a_{k-1}b^{k-2}+\dots+a_{2}b+a_{1})+a_{0} \\&#10;&amp;=b(b(a_{k}b^{k-2}+a_{k-1}b^{k-3}+\dots+a_{2})+a_{1})+a_{0} \\&#10;&amp;=\dots&#10;\end{aligned}" data-display="true"><code>\begin{aligned}&#10;n&amp;=a_{k}b^{k}+a_{k-1}b^{k-1}+\dots+a_{2}b^{2}+a_{1}b+a_{0} \\&#10;&amp;=b(a_{k}b^{k-1}+a_{k-1}b^{k-2}+\dots+a_{2}b+a_{1})+a_{0} \\&#10;&amp;=b(b(a_{k}b^{k-2}+a_{k-1}b^{k-3}+\dots+a_{2})+a_{1})+a_{0} \\&#10;&amp;=\dots&#10;\end{aligned}</code></span>
那么要从 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 构造它的 base-<span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 展开，就相当于不停去除以 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span>，取余数，就得到了 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 进制下的低位到高位。

二进制的加法，乘法运算：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Add}{$a, b$: positive integers}
    \State \Comment{the binary expansions of $a$ and $b$ are $(a_{n-1}, a_{n-2}, \ldots, a_0)_2$ and $(b_{n-1}, b_{n-2}, \ldots, b_0)_2$, respectively}
    \State $c = 0$
    \For{$j = 0$ \To $n - 1$}
      \State $d = \lfloor (a_j + b_j + c)/2 \rfloor$
      \State $s_j = a_j + b_j + c - 2d$
      \State $c = d$
    \EndFor
    \State $s_n = c$
    \Return $(s_0, s_1, \ldots, s_n)$ \Comment{the binary expansion of the sum is $(s_n, s_{n-1}, \ldots, s_0)_2$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
<span class="course-math" data-tex="O(n)" data-display="false"><code>O(n)</code></span> bit additions

<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Multiply}{$a, b$: positive integers}
    \State \Comment{the binary expansions of $a$ and $b$ are $(a_{n-1}, a_{n-2}, \ldots, a_0)_2$ and $(b_{n-1}, b_{n-2}, \ldots, b_0)_2$, respectively}
    \For{$j = 0$ \To $n - 1$}
      \If{$b_j == 1$}
        \State $c_j = a$ shifted $j$ places
      \Else
        \State $c_j = 0$
      \EndIf
    \EndFor
    \State \Comment{$c_0, c_1, \ldots, c_{n-1}$ are the partial products}
    \State $p = 0$
    \For{$j = 0$ \To $n - 1$}
      \State $p = p + c_j$
    \EndFor
    \Return $p$ \Comment{$p$ is the value of $ab$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
<span class="course-math" data-tex="O(n^{2})" data-display="false"><code>O(n^{2})</code></span> shifts and <span class="course-math" data-tex="O(n^{2})" data-display="false"><code>O(n^{2})</code></span> bit additions

这是因为：
<span class="course-math course-math-display" data-tex="ab=b_{0}(a\cdot2^{0})+b_{1}(a\cdot2^{1})+\dots+b_{n-1}(a\cdot2^{n-1})" data-display="true"><code>ab=b_{0}(a\cdot2^{0})+b_{1}(a\cdot2^{1})+\dots+b_{n-1}(a\cdot2^{n-1})</code></span>
那么只需要把 <span class="course-math" data-tex="b_{j}=1" data-display="false"><code>b_{j}=1</code></span> 的那些 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 的移位加起来。

一个朴素的除法：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Division-Algorithm}{$a$: integer, $d$: positive integer}
    \State $q = 0$
    \State $r = \vert a \vert$
    \While{$r \ge d$}
      \State $r = r - d$
      \State $q = q + 1$
    \EndWhile
    \If{$a &lt; 0$ and $r &gt; 0$}
      \State $r = d - r$
      \State $q = -(q + 1)$
    \EndIf
    \Return $(q, r)$ \Comment{$q = a$ \textbf{div} $d$ is the quotient, $r = a$ \textbf{mod} $d$ is the remainder}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>
<span class="course-math" data-tex="O(q \log a)" data-display="false"><code>O(q \log a)</code></span> bit operations. But there exist more efficient algorithms with complexity <span class="course-math" data-tex="O(n^{2})" data-display="false"><code>O(n^{2})</code></span>, where <span class="course-math" data-tex="n = \max(\log a, \log d)" data-display="false"><code>n = \max(\log a, \log d)</code></span>

补充：若 <span class="course-math" data-tex="a&lt;0" data-display="false"><code>a&lt;0</code></span> 且恰好整除（<span class="course-math" data-tex="r=0" data-display="false"><code>r=0</code></span>），上面的算法中还需令 <span class="course-math" data-tex="q=-q" data-display="false"><code>q=-q</code></span>。
可以通过分治来优化：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Division2}{$a, d \in \mathbb{N}, d \ge 1$}
    \If{$a &lt; d$}
      \Return $(0, a)$
    \EndIf
    \State $(q, r) =$ \Call{Division2}{$\lfloor a/2 \rfloor, d$}
    \State $q = 2q$
    \State $r = 2r$
    \If{$a$ is odd}
      \State $r = r + 1$
    \EndIf
    \If{$r \ge d$}
      \State $r = r - d$
      \State $q = q + 1$
    \EndIf
    \Return $(q, r)$
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

这相当于把 <span class="course-math" data-tex="a=dq+r" data-display="false"><code>a=dq+r</code></span> 写成 <span class="course-math" data-tex="a / 2=d \cdot q / 2+r / 2" data-display="false"><code>a / 2=d \cdot q / 2+r / 2</code></span>，然后去处理奇偶性细节。每次缩小一半，所以这个是 <span class="course-math" data-tex="O(\log q \log a)=O(n^{2})" data-display="false"><code>O(\log q \log a)=O(n^{2})</code></span> 的。

模指数算法：
<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Modular-Exponentiation}{$b$: integer, $n = (a_{k-1}a_{k-2} \ldots a_1 a_0)_2$, $m$: positive integers}
    \State $x = 1$
    \State $\mathit{power} = b \bmod m$
    \For{$i = 0$ \To $k - 1$}
      \If{$a_i == 1$}
        \State $x = (x \cdot \mathit{power}) \bmod m$
      \EndIf
      \State $\mathit{power} = (\mathit{power} \cdot \mathit{power}) \bmod m$
    \EndFor
    \Return $x$ \Comment{$x$ equals $b^{n} \bmod m$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>

复杂度是 <span class="course-math" data-tex="O((\log m) ^{2}\log n)=O(n^{3})" data-display="false"><code>O((\log m) ^{2}\log n)=O(n^{3})</code></span>。
这是因为：
<span class="course-math course-math-display" data-tex="b^{n}=b^{a_{k-1}2^{k-1}}\cdot b^{a_{k-2}2^{k-2}}\cdot\dots \cdot b^{a_{1} 2^{1}} b^{a_{0}}" data-display="true"><code>b^{n}=b^{a_{k-1}2^{k-1}}\cdot b^{a_{k-2}2^{k-2}}\cdot\dots \cdot b^{a_{1} 2^{1}} b^{a_{0}}</code></span>
注意这里 <span class="course-math" data-tex="a_{i}\in \{ 0,1 \}" data-display="false"><code>a_{i}\in \{ 0,1 \}</code></span>，然后 <span class="course-math" data-tex="b^{2^{k-1}}=(b^{2^{k-2}})^{2}" data-display="false"><code>b^{2^{k-1}}=(b^{2^{k-2}})^{2}</code></span>。那么我们不断把 <span class="course-math" data-tex="b" data-display="false"><code>b</code></span> 平方，然后在 <span class="course-math" data-tex="a_{i}=1" data-display="false"><code>a_{i}=1</code></span> 的时候就乘到答案里去。


## 素数与合数
{: #section-3 }


唯一分解定理 / 算术基本定理：每个大于 <span class="course-math" data-tex="1" data-display="false"><code>1</code></span> 的整数都可以用唯一的方式写成：一个素数，或按不减的顺序排列的至少两个素数的乘积。

若 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 是合数，则存在一个 <span class="course-math" data-tex="\leq \sqrt{n}" data-display="false"><code>\leq \sqrt{n}</code></span> 的素因子（prime divisor）。

<span class="course-math" data-tex="\gcd(a,b)" data-display="false"><code>\gcd(a,b)</code></span>：最大公因数。
<span class="course-math" data-tex="\operatorname{lcm}(a,b)" data-display="false"><code>\operatorname{lcm}(a,b)</code></span>：最小公倍数。
若把 <span class="course-math" data-tex="a,b" data-display="false"><code>a,b</code></span> 用算术基本定理分解了，那么
<span class="course-math course-math-display" data-tex="\gcd(a,b)=p_{1}^{\min(a_{1},b_{1})}p_{2}^{\min(a_{2},b_{2})}\dots p_{n}^{\min(a_{n},b_{n})}" data-display="true"><code>\gcd(a,b)=p_{1}^{\min(a_{1},b_{1})}p_{2}^{\min(a_{2},b_{2})}\dots p_{n}^{\min(a_{n},b_{n})}</code></span>
<span class="course-math course-math-display" data-tex="\operatorname{lcm}(a,b)=p_{1}^{\max(a_{1},b_{1})}p_{2}^{\max(a_{2},b_{2})}\dots p_{n}^{\max(a_{n},b_{n})}" data-display="true"><code>\operatorname{lcm}(a,b)=p_{1}^{\max(a_{1},b_{1})}p_{2}^{\max(a_{2},b_{2})}\dots p_{n}^{\max(a_{n},b_{n})}</code></span>

### 欧几里得算法（辗转相除法, Euclidean Algorithm）
{: #section-4 }


<pre class="course-pseudocode">\begin{algorithm}
\begin{algorithmic}
  \Procedure{Gcd}{$a, b$: positive integers}
    \State $x = a$
    \State $y = b$
    \While{$y \ne 0$}
      \State $r = x \bmod y$
      \State $x = y$
      \State $y = r$
    \EndWhile
    \Return $x$ \Comment{$\gcd(a, b)$ is $x$}
  \EndProcedure
\end{algorithmic}
\end{algorithm}
</pre>


设 <span class="course-math" data-tex="a&gt;b" data-display="false"><code>a&gt;b</code></span>，欧几里得算法中，while 循环执行的次数是 <span class="course-math" data-tex="O(\log b)" data-display="false"><code>O(\log b)</code></span>。若考虑除法操作的复杂度 <span class="course-math" data-tex="O(\log ^{2}a)" data-display="false"><code>O(\log ^{2}a)</code></span>，总的复杂度可以写成 <span class="course-math" data-tex="O(\log ^{3}a)" data-display="false"><code>O(\log ^{3}a)</code></span>。这是多项式时间的。

### 正确性
{: #section-5 }


欧几里得算法的正确性依赖于这个引理：
<span class="course-math course-math-display" data-tex="a=bq+r\to\gcd(a,b)=\gcd(b,r)" data-display="true"><code>a=bq+r\to\gcd(a,b)=\gcd(b,r)</code></span>
证明：令 <span class="course-math" data-tex="D_{n}" data-display="false"><code>D_{n}</code></span> 表示 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 的所有因子组成的集合，那么 <span class="course-math" data-tex="\gcd(a,b)=\max (D_{a}\cap D_{b})" data-display="false"><code>\gcd(a,b)=\max (D_{a}\cap D_{b})</code></span> 。只需证明
<span class="course-math course-math-display" data-tex="D_{a}\cap D_{b}=D_{b}\cap D_{r}" data-display="true"><code>D_{a}\cap D_{b}=D_{b}\cap D_{r}</code></span>
这很容易说明：
- 若 <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> 是 <span class="course-math" data-tex="a,b" data-display="false"><code>a,b</code></span> 的因数，那它也是 <span class="course-math" data-tex="r=a-bq" data-display="false"><code>r=a-bq</code></span> 的因数，即 <span class="course-math" data-tex="\text{LHS}\subseteq\text{RHS}" data-display="false"><code>\text{LHS}\subseteq\text{RHS}</code></span>。
- 若 <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> 是 <span class="course-math" data-tex="b,r" data-display="false"><code>b,r</code></span> 的因数，那它也是 <span class="course-math" data-tex="a=bq+r" data-display="false"><code>a=bq+r</code></span> 的因数，即 <span class="course-math" data-tex="\text{RHS}\subseteq\text{LHS}" data-display="false"><code>\text{RHS}\subseteq\text{LHS}</code></span>。
- 那么 <span class="course-math" data-tex="\text{LHS}=\text{RHS}" data-display="false"><code>\text{LHS}=\text{RHS}</code></span>。

### 时间复杂度证明
{: #section-6 }


 while 循环的次数 <span class="course-math" data-tex="n=O(\log b)" data-display="false"><code>n=O(\log b)</code></span> 的。一种证明方法：
- 每次除法：<span class="course-math" data-tex="r_{i+2}=r_{i}\bmod r_{i+1}" data-display="false"><code>r_{i+2}=r_{i}\bmod r_{i+1}</code></span>，这里 <span class="course-math" data-tex="r_{1}=b" data-display="false"><code>r_{1}=b</code></span>。
- 我们声称 <span class="course-math" data-tex="r_{i+2}&lt; \frac{1}{2}r_{i}" data-display="false"><code>r_{i+2}&lt; \frac{1}{2}r_{i}</code></span>。分类证明：
- 若 <span class="course-math" data-tex="r_{i+1}\leq \frac{1}{2}r_{i}" data-display="false"><code>r_{i+1}\leq \frac{1}{2}r_{i}</code></span>，那么直接得到 <span class="course-math" data-tex="r_{i+2}&lt;r_{i+1}\leq \frac{1}{2}r_{i}" data-display="false"><code>r_{i+2}&lt;r_{i+1}\leq \frac{1}{2}r_{i}</code></span>。
- 若 <span class="course-math" data-tex="r_{i+1}&gt; \frac{1}{2} r_{i}" data-display="false"><code>r_{i+1}&gt; \frac{1}{2} r_{i}</code></span>，那么得到 <span class="course-math" data-tex="r_{i+2}=r_{i}\bmod r_{i+1}=r_{i}-r_{i+1}&lt; \frac{1}{2}r_{i}" data-display="false"><code>r_{i+2}=r_{i}\bmod r_{i+1}=r_{i}-r_{i+1}&lt; \frac{1}{2}r_{i}</code></span>.
- 最后 <span class="course-math" data-tex="r_{n}\geq1" data-display="false"><code>r_{n}\geq1</code></span>，于是：

<span class="course-math course-math-display" data-tex="b=r_{1}&gt;2r_{3}&gt;2^{2}r_{5}&gt; \dots&gt; 2^{i}r_{2i+1} &gt; \dots &gt; 2^{(n-1)/2} r_{n}\geq 2^{(n-1) / 2}" data-display="true"><code>b=r_{1}&gt;2r_{3}&gt;2^{2}r_{5}&gt; \dots&gt; 2^{i}r_{2i+1} &gt; \dots &gt; 2^{(n-1)/2} r_{n}\geq 2^{(n-1) / 2}</code></span>
- 于是 <span class="course-math" data-tex="\frac{n-1}{2}\leq \log(b)" data-display="false"><code>\frac{n-1}{2}\leq \log(b)</code></span>，有 <span class="course-math" data-tex="n=O(\log b)" data-display="false"><code>n=O(\log b)</code></span>。

另一种证明方法：注意到
<span class="course-math course-math-display" data-tex="q_{1},q_{2}, \dots, q _{n-1}\geq1, \quad q _{n} \geq2" data-display="true"><code>q_{1},q_{2}, \dots, q _{n-1}\geq1, \quad q _{n} \geq2</code></span>
那么
<span class="course-math course-math-display" data-tex="\begin{aligned}&#10;&amp;r_{n}\geq 1 = f_{2} \\&#10;\implies &amp;r_{n-1}\geq 2r_{n} \geq 2f_{2}=f_{3} \\&#10;\implies &amp;r_{n-2}\geq r_{n-1}+r_{n}\geq f_{3} + f_{2} = f_{4} \\&#10;&amp;\dots \\&#10;\implies &amp; r_{2}\geq r_{3}+r_{4}\geq f_{n-1}+f_{n-2}=f_{n} \\&#10;\implies &amp; b=r_{1}\geq r_{2}+r_{3}\geq f_{n+1}=\Omega(c^{n}) &#10;\end{aligned}" data-display="true"><code>\begin{aligned}&#10;&amp;r_{n}\geq 1 = f_{2} \\&#10;\implies &amp;r_{n-1}\geq 2r_{n} \geq 2f_{2}=f_{3} \\&#10;\implies &amp;r_{n-2}\geq r_{n-1}+r_{n}\geq f_{3} + f_{2} = f_{4} \\&#10;&amp;\dots \\&#10;\implies &amp; r_{2}\geq r_{3}+r_{4}\geq f_{n-1}+f_{n-2}=f_{n} \\&#10;\implies &amp; b=r_{1}\geq r_{2}+r_{3}\geq f_{n+1}=\Omega(c^{n}) &#10;\end{aligned}</code></span>
于是 <span class="course-math" data-tex="n=O(\log b)" data-display="false"><code>n=O(\log b)</code></span>。




### 裴蜀定理（Bezout's Theorem）
{: #section-7 }


**裴蜀定理**：<span class="course-math" data-tex="a,b" data-display="false"><code>a,b</code></span> 的最大公因数可以写成 <span class="course-math" data-tex="a,b" data-display="false"><code>a,b</code></span> 的线性组合：
<span class="course-math course-math-display" data-tex="d=\gcd(a,b)=sa+tb" data-display="true"><code>d=\gcd(a,b)=sa+tb</code></span>

证明：考虑欧几里得算法的步骤：

<span class="course-math course-math-display" data-tex="\begin{aligned}&#10;r_0 &amp;= r_1q_1+r_2 &amp;\quad 0\le r_2&lt;r_1,\\&#10;r_1 &amp;= r_2q_2+r_3 &amp;\quad 0\le r_3&lt;r_2,\\&#10;&amp;\ \ \vdots &amp; \\&#10;r_{n-2} &amp;= r_{n-1}q_{n-1}+r_n &amp;\quad 0\le r_n&lt;r_{n-1},\\&#10;r_{n-1} &amp;= r_nq_n\,.&#10;\end{aligned}" data-display="true"><code>\begin{aligned}&#10;r_0 &amp;= r_1q_1+r_2 &amp;\quad 0\le r_2&lt;r_1,\\&#10;r_1 &amp;= r_2q_2+r_3 &amp;\quad 0\le r_3&lt;r_2,\\&#10;&amp;\ \ \vdots &amp; \\&#10;r_{n-2} &amp;= r_{n-1}q_{n-1}+r_n &amp;\quad 0\le r_n&lt;r_{n-1},\\&#10;r_{n-1} &amp;= r_nq_n\,.&#10;\end{aligned}</code></span>

那么从最后一步开始往前代入：
<span class="course-math course-math-display" data-tex="\gcd(a,b)=r_{n}=r_{n-2}-r_{n-1}q_{n-1}=\dots=sa+tb" data-display="true"><code>\gcd(a,b)=r_{n}=r_{n-2}-r_{n-1}q_{n-1}=\dots=sa+tb</code></span>
这是一个构造性证明，我们找到了一组线性组合。然而，其实 <span class="course-math" data-tex="d=sa+tb" data-display="false"><code>d=sa+tb</code></span> 可以有不止一种线性组合，我们只要找 <span class="course-math" data-tex="s&#x27;a+t&#x27;b=0" data-display="false"><code>s&#x27;a+t&#x27;b=0</code></span> 的解，把它加到原来找到的 <span class="course-math" data-tex="sa+tb" data-display="false"><code>sa+tb</code></span> 上即可构造其他解。

可以用扩展欧几里得算法（Extended Euclidean algorithm）找到裴蜀恒等式。

**推论1：**
<span class="course-math course-math-display" data-tex="a\mid bc \land \gcd(a,b)=1\to a\mid c" data-display="true"><code>a\mid bc \land \gcd(a,b)=1\to a\mid c</code></span>
用裴蜀定理证明：存在 <span class="course-math" data-tex="s,t" data-display="false"><code>s,t</code></span> 使得
<span class="course-math course-math-display" data-tex="\gcd(a,b)=1=sa+tb" data-display="true"><code>\gcd(a,b)=1=sa+tb</code></span>
那么
<span class="course-math course-math-display" data-tex="c=sac+tbc" data-display="true"><code>c=sac+tbc</code></span>
由于 <span class="course-math" data-tex="a\mid bc" data-display="false"><code>a\mid bc</code></span>，那么 <span class="course-math" data-tex="a\mid (sac+tbc)=c" data-display="false"><code>a\mid (sac+tbc)=c</code></span>。

**推论 2：** 若素数 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 满足 <span class="course-math" data-tex="p\mid a_{1}a_{2}a_{3}\dots a_{n}" data-display="false"><code>p\mid a_{1}a_{2}a_{3}\dots a_{n}</code></span>，那么 存在 <span class="course-math" data-tex="i" data-display="false"><code>i</code></span> 使得 <span class="course-math" data-tex="p\mid a_{i}" data-display="false"><code>p\mid a_{i}</code></span>.

用这个推论可以证明素数分解的唯一性。

**定理：** 若 <span class="course-math" data-tex="ac\equiv bc \pmod{m}" data-display="false"><code>ac\equiv bc \pmod{m}</code></span> 且 <span class="course-math" data-tex="\gcd(c,m)=1" data-display="false"><code>\gcd(c,m)=1</code></span>，那么 <span class="course-math" data-tex="a\equiv b\pmod{m}" data-display="false"><code>a\equiv b\pmod{m}</code></span>。


### 梅森素数（Mersenne Primes）
{: #section-8 }


梅森素数：可以写成 <span class="course-math" data-tex="2^{p}-1" data-display="false"><code>2^{p}-1</code></span> 形式的素数，其中 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 是素数。

目前最大的素数都是通过梅森素数的形式构造的。


### 素数相关的猜想
{: #section-9 }


**哥德巴赫猜想（Goldbach's Conjecture，1+1）：** 每个大于 <span class="course-math" data-tex="2" data-display="false"><code>2</code></span> 的偶数都能写成两个素数的和。
- 陈景润（1973, 1+2）：充分大的偶数可以写成（1 个素数）+（1 个素数或 2 个素数的积）。用筛法（Sieve Method）做的最好的成果。

**孪生素数猜想（Twin-prime Conjecture）：** 有无穷多组孪生素数（在无穷远处也有孪生素数）。
- 张益唐：有无穷多对相邻素数的距离小于某个常数（7000 万）。


## 线性同余式
{: #section-10 }


线性同余式（Linear Congruence）：
<span class="course-math course-math-display" data-tex="ax\equiv b\pmod{m}" data-display="true"><code>ax\equiv b\pmod{m}</code></span>
其中 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 是一个变量。一般我们考虑的是整数环 <span class="course-math" data-tex="\mathbb{Z}_{m}" data-display="false"><code>\mathbb{Z}_{m}</code></span> 中的解，这个解往上 <span class="course-math" data-tex="+km" data-display="false"><code>+km</code></span> 也是解。

**定义模逆（Modular Inverse）：** 若
<span class="course-math course-math-display" data-tex="\overline{a}a\equiv1\pmod{m}" data-display="true"><code>\overline{a}a\equiv1\pmod{m}</code></span>
那么称 <span class="course-math" data-tex="\overline{a}" data-display="false"><code>\overline{a}</code></span> 为 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 模 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 的一个逆。

**定理：** 若 <span class="course-math" data-tex="a,m" data-display="false"><code>a,m</code></span> 互素，那么 <span class="course-math" data-tex="a" data-display="false"><code>a</code></span> 模 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 的逆存在。反过来也成立。
<span class="course-math course-math-display" data-tex="\gcd(a,m)=1 \leftrightarrow \overline{a}\,\text{exists}" data-display="true"><code>\gcd(a,m)=1 \leftrightarrow \overline{a}\,\text{exists}</code></span>
进一步，若 <span class="course-math" data-tex="a,m" data-display="false"><code>a,m</code></span> 互素，那么这个存在的逆，模 <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 是**唯一的**。
**证明：**
- 由裴蜀定理：

<span class="course-math course-math-display" data-tex="\gcd(a,m)=1=sa+tm\implies sa=1-tm\equiv1\pmod{m}\implies \overline{a}=s" data-display="true"><code>\gcd(a,m)=1=sa+tm\implies sa=1-tm\equiv1\pmod{m}\implies \overline{a}=s</code></span>
- 唯一性：假设不唯一，也就是说存在 <span class="course-math" data-tex="a_{1}\not\equiv a_{2}\pmod{m}" data-display="false"><code>a_{1}\not\equiv a_{2}\pmod{m}</code></span> 使得 <span class="course-math" data-tex="a_{1}a\equiv a_{2}a\equiv 1\pmod{m}" data-display="false"><code>a_{1}a\equiv a_{2}a\equiv 1\pmod{m}</code></span>。那么有 <span class="course-math" data-tex="m\mid(a_{1}-a_{2})a\implies m\mid a_{1}-a_{2}" data-display="false"><code>m\mid(a_{1}-a_{2})a\implies m\mid a_{1}-a_{2}</code></span>。那么就有 <span class="course-math" data-tex="a_{1}\equiv a_{2}\pmod{m}" data-display="false"><code>a_{1}\equiv a_{2}\pmod{m}</code></span>，矛盾。

当模逆存在时（<span class="course-math" data-tex="\gcd(a,m)=1" data-display="false"><code>\gcd(a,m)=1</code></span>），求解线性同余式，只需要找到 <span class="course-math" data-tex="\overline{a}=s" data-display="false"><code>\overline{a}=s</code></span>，其中 <span class="course-math" data-tex="1=sa+tm" data-display="false"><code>1=sa+tm</code></span>。

解的个数：

**Theorem**\* Let <span class="course-math" data-tex="d=\gcd(a,m)" data-display="false"><code>d=\gcd(a,m)</code></span> and <span class="course-math" data-tex="m&#x27;=m/d" data-display="false"><code>m&#x27;=m/d</code></span>. The congruence <span class="course-math" data-tex="ax\equiv b\pmod m" data-display="false"><code>ax\equiv b\pmod m</code></span> has solutions if and only if <span class="course-math" data-tex="d\mid b" data-display="false"><code>d\mid b</code></span>. If <span class="course-math" data-tex="d\mid b" data-display="false"><code>d\mid b</code></span>, then there are exactly <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> solutions. If <span class="course-math" data-tex="x_0" data-display="false"><code>x_0</code></span> is a solution, then the other solutions are given by <span class="course-math" data-tex="x_0+m&#x27;,x_0+2m&#x27;,\dots,x_0+(d-1)m&#x27;" data-display="false"><code>x_0+m&#x27;,x_0+2m&#x27;,\dots,x_0+(d-1)m&#x27;</code></span>.

**Proof.**

1) "only if": If <span class="course-math" data-tex="x_0" data-display="false"><code>x_0</code></span> is a solution, then <span class="course-math" data-tex="ax_0-b=km" data-display="false"><code>ax_0-b=km</code></span>. Thus, <span class="course-math" data-tex="ax_0-km=b" data-display="false"><code>ax_0-km=b</code></span>. Since <span class="course-math" data-tex="d" data-display="false"><code>d</code></span> divides <span class="course-math" data-tex="ax_0-km" data-display="false"><code>ax_0-km</code></span>, we must have <span class="course-math" data-tex="d\mid b" data-display="false"><code>d\mid b</code></span>.
2) "if": Suppose that <span class="course-math" data-tex="d\mid b" data-display="false"><code>d\mid b</code></span>. Let <span class="course-math" data-tex="b=kd" data-display="false"><code>b=kd</code></span>. There exist integers <span class="course-math" data-tex="s,t" data-display="false"><code>s,t</code></span> such that <span class="course-math" data-tex="d=as+mt" data-display="false"><code>d=as+mt</code></span>. Multiply both sides by <span class="course-math" data-tex="k" data-display="false"><code>k</code></span>. Then <span class="course-math" data-tex="b=ask+mtk" data-display="false"><code>b=ask+mtk</code></span>. Let <span class="course-math" data-tex="x_0=sk" data-display="false"><code>x_0=sk</code></span>. Then <span class="course-math" data-tex="ax_0\equiv b\pmod m" data-display="false"><code>ax_0\equiv b\pmod m</code></span>.
3) "<span class="course-math" data-tex="\#=d" data-display="false"><code>\#=d</code></span>": <span class="course-math" data-tex="ax_0\equiv b\pmod m" data-display="false"><code>ax_0\equiv b\pmod m</code></span> <span class="course-math" data-tex="ax_1\equiv b\pmod m" data-display="false"><code>ax_1\equiv b\pmod m</code></span> imply that <span class="course-math" data-tex="m\mid a(x_1-x_0)" data-display="false"><code>m\mid a(x_1-x_0)</code></span> and <span class="course-math" data-tex="m&#x27;\mid a&#x27;(x_1-x_0)" data-display="false"><code>m&#x27;\mid a&#x27;(x_1-x_0)</code></span>. This implies further that <span class="course-math" data-tex="x_1=x_0+km&#x27;" data-display="false"><code>x_1=x_0+km&#x27;</code></span>, where <span class="course-math" data-tex="k=0,1,\dots,d-1" data-display="false"><code>k=0,1,\dots,d-1</code></span>.


### 中国剩余定理（The Chinese Remainder Theorem, CRT）
{: #section-11 }


若 <span class="course-math" data-tex="m_{1},m_{2},\dots,m_{n}" data-display="false"><code>m_{1},m_{2},\dots,m_{n}</code></span> **两两互素**，那么线性同余方程组
<span class="course-math course-math-display" data-tex="\begin{aligned}&#10;x\equiv a_{1}\pmod{m_{1}} \\&#10;x\equiv a_{2}\pmod{m_{2}} \\&#10;\vdots \\&#10;x\equiv a_{n}\pmod{m_{n}}&#10;\end{aligned}" data-display="true"><code>\begin{aligned}&#10;x\equiv a_{1}\pmod{m_{1}} \\&#10;x\equiv a_{2}\pmod{m_{2}} \\&#10;\vdots \\&#10;x\equiv a_{n}\pmod{m_{n}}&#10;\end{aligned}</code></span>
有模 <span class="course-math" data-tex="m=m_{1}m_{2}\dots m_{n}" data-display="false"><code>m=m_{1}m_{2}\dots m_{n}</code></span> 意义上的唯一解。
**证明。**
- 令 <span class="course-math" data-tex="M_{k}=m / m_{k}" data-display="false"><code>M_{k}=m / m_{k}</code></span>，那么有 <span class="course-math" data-tex="\gcd(M_{k},m_{k})=1" data-display="false"><code>\gcd(M_{k},m_{k})=1</code></span>。那么存在一个 <span class="course-math" data-tex="y_{k}" data-display="false"><code>y_{k}</code></span> 是 <span class="course-math" data-tex="M_{k}" data-display="false"><code>M_{k}</code></span> 模 <span class="course-math" data-tex="m_{k}" data-display="false"><code>m_{k}</code></span> 的逆，也就是

<span class="course-math course-math-display" data-tex="M_{k}y_{k}\equiv1\pmod{m_{k}}" data-display="true"><code>M_{k}y_{k}\equiv1\pmod{m_{k}}</code></span>
- 构造

<span class="course-math course-math-display" data-tex="x=\sum _{i=1}^{n}a_{i}M_{i}y_{i}" data-display="true"><code>x=\sum _{i=1}^{n}a_{i}M_{i}y_{i}</code></span>
- 那么 <span class="course-math" data-tex="x" data-display="false"><code>x</code></span> 满足线性方程组，因为：

<span class="course-math course-math-display" data-tex="x\equiv a_{j}M_{j}y_{j}\equiv a_{j}\pmod{m_{j}}" data-display="true"><code>x\equiv a_{j}M_{j}y_{j}\equiv a_{j}\pmod{m_{j}}</code></span>
**唯一性。** 可以证明这个解是唯一的。


另一种求线性方程组的方式：Back Substitution / 回代。
- 例如，从 <span class="course-math" data-tex="x\equiv 2 \pmod{3}" data-display="false"><code>x\equiv 2 \pmod{3}</code></span> 得到 <span class="course-math" data-tex="x=3k+2" data-display="false"><code>x=3k+2</code></span>；从 <span class="course-math" data-tex="x\equiv3\pmod{5}" data-display="false"><code>x\equiv3\pmod{5}</code></span> ，代入得到 <span class="course-math" data-tex="3k+2\equiv3\pmod{5}" data-display="false"><code>3k+2\equiv3\pmod{5}</code></span>，进一步得到 <span class="course-math" data-tex="k\equiv2\pmod{5}" data-display="false"><code>k\equiv2\pmod{5}</code></span>，则 <span class="course-math" data-tex="k=5l+2" data-display="false"><code>k=5l+2</code></span>，再代入得 <span class="course-math" data-tex="x=15l+8" data-display="false"><code>x=15l+8</code></span>。以此类推。

若模数不互素：拆。例如方程组 <span class="course-math" data-tex="x\equiv8\pmod{15}, x\equiv2\pmod{21}" data-display="false"><code>x\equiv8\pmod{15}, x\equiv2\pmod{21}</code></span>，模数不互素，那么可以拆：
- 把 <span class="course-math" data-tex="x\equiv8 \pmod{15}" data-display="false"><code>x\equiv8 \pmod{15}</code></span> 写成 <span class="course-math" data-tex="x=15k+8" data-display="false"><code>x=15k+8</code></span>，那么可以拆 <span class="course-math" data-tex="x\equiv2 \pmod{3}" data-display="false"><code>x\equiv2 \pmod{3}</code></span>，<span class="course-math" data-tex="x\equiv3\pmod{5}" data-display="false"><code>x\equiv3\pmod{5}</code></span> 两个方程。
- 另一个方程也类似。

## 费马小定理
{: #section-12 }


**费马小定理（Fermat’s little theorem）**：若 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 是素数且 <span class="course-math" data-tex="p\not\mid x" data-display="false"><code>p\not\mid x</code></span>，有
<span class="course-math course-math-display" data-tex="x^{p-1}\equiv1 \pmod{p}" data-display="true"><code>x^{p-1}\equiv1 \pmod{p}</code></span>
证明：只需证明：
<span class="course-math course-math-display" data-tex="\{ 1,2, \dots, p-1 \}=\{ x,2x, \dots , (p-1)x\quad\pmod{p} \}" data-display="true"><code>\{ 1,2, \dots, p-1 \}=\{ x,2x, \dots , (p-1)x\quad\pmod{p} \}</code></span>
那么就有：
<span class="course-math course-math-display" data-tex="1 \cdot2\cdot \dots \cdot (p-1)\equiv x \cdot 2x \cdot \dots \cdot (p-1)x \pmod{p}" data-display="true"><code>1 \cdot2\cdot \dots \cdot (p-1)\equiv x \cdot 2x \cdot \dots \cdot (p-1)x \pmod{p}</code></span>
那么由于 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 是素数， <span class="course-math" data-tex="2, 3, \dots, p-1" data-display="false"><code>2, 3, \dots, p-1</code></span> 都与 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 互素。于是可以除掉，就得到
<span class="course-math course-math-display" data-tex="x^{p-1}\equiv1 \pmod{p}" data-display="true"><code>x^{p-1}\equiv1 \pmod{p}</code></span>

### 欧拉定理
{: #section-13 }


欧拉函数（Euler's totient function）： <span class="course-math" data-tex="\phi(n)" data-display="false"><code>\phi(n)</code></span> ，表示 <span class="course-math" data-tex="\mathbb{Z}_{n}" data-display="false"><code>\mathbb{Z}_{n}</code></span> 中与 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 互素的数的个数：
<span class="course-math course-math-display" data-tex="\phi(n):= \# \{ x\in \mathbb{Z}_{n}\mid \gcd(x,n)=1 \}" data-display="true"><code>\phi(n):= \# \{ x\in \mathbb{Z}_{n}\mid \gcd(x,n)=1 \}</code></span>
- <span class="course-math" data-tex="\phi(p)=p-1" data-display="false"><code>\phi(p)=p-1</code></span>
- <span class="course-math" data-tex="\phi(pq)=(p-1)(q-1)" data-display="false"><code>\phi(pq)=(p-1)(q-1)</code></span>，其中 <span class="course-math" data-tex="p,q" data-display="false"><code>p,q</code></span> 为不同素数。（这是：<span class="course-math" data-tex="(pq-1) - (q-1)-(p-1)" data-display="false"><code>(pq-1) - (q-1)-(p-1)</code></span>）
- <span class="course-math" data-tex="\phi (p^{i})=p^{i}-p^{i-1}" data-display="false"><code>\phi (p^{i})=p^{i}-p^{i-1}</code></span>

**欧拉定理（Euler's Theorem）：** 若 <span class="course-math" data-tex="\gcd(x,n)=1" data-display="false"><code>\gcd(x,n)=1</code></span>，则
<span class="course-math course-math-display" data-tex="x^{\phi(n)}\equiv1 \pmod{n}" data-display="true"><code>x^{\phi(n)}\equiv1 \pmod{n}</code></span>


## 本原根 / 生成元（Primitive Root）
{: #section-14 }


模素数 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 的本原根是一个整数 <span class="course-math" data-tex="r\in \mathbb{Z}_{p}" data-display="false"><code>r\in \mathbb{Z}_{p}</code></span> 使得所有 <span class="course-math" data-tex="\mathbb{Z}_{p}" data-display="false"><code>\mathbb{Z}_{p}</code></span> 中的非零元素都是 <span class="course-math" data-tex="r" data-display="false"><code>r</code></span> 的幂。
- 例如，<span class="course-math" data-tex="3" data-display="false"><code>3</code></span> 是 <span class="course-math" data-tex="\mathbb{Z}_{7}" data-display="false"><code>\mathbb{Z}_{7}</code></span> 的本原根。


## 总结
{: #section-15 }



- Division, Primes

  <span class="course-math" data-tex="a=dq+r\qquad q=a\ \text{div}\ d\qquad r=a\ \text{mod}\ d" data-display="false"><code>a=dq+r\qquad q=a\ \text{div}\ d\qquad r=a\ \text{mod}\ d</code></span>

- Congruence

  <span class="course-math" data-tex="a\equiv b\pmod m" data-display="false"><code>a\equiv b\pmod m</code></span> if <span class="course-math" data-tex="m" data-display="false"><code>m</code></span> divides <span class="course-math" data-tex="a-b" data-display="false"><code>a-b</code></span>

- Greatest Common Divisor (GCD)

  (extended) Euclidean algorithm
  find the modular inverse
  solve linear congruence <span class="course-math" data-tex="ax\equiv b\pmod m" data-display="false"><code>ax\equiv b\pmod m</code></span> (<span class="course-math" data-tex="\gcd(a,m)=1" data-display="false"><code>\gcd(a,m)=1</code></span>)
  Chinese Remainder Theorem / back substitution

- Euler's Theorem / Fermat's Little Theorem

  <span class="course-math" data-tex="x^{\phi(n)}\equiv1\bmod n" data-display="false"><code>x^{\phi(n)}\equiv1\bmod n</code></span> if <span class="course-math" data-tex="\gcd(x,n)=1" data-display="false"><code>\gcd(x,n)=1</code></span>
  <span class="course-math" data-tex="x^{p-1}\equiv1\bmod p" data-display="false"><code>x^{p-1}\equiv1\bmod p</code></span> if <span class="course-math" data-tex="x\not\equiv0\bmod p" data-display="false"><code>x\not\equiv0\bmod p</code></span>
{% endraw %}
