---
title: "Hypothesis Testing - 假设检验"
course_id: "probability-statistics"
course_title: "概率与统计"
section: ""
status: "completed"
created_at: "2026-12-16T21:09:32+08:00"
updated_at: "2027-01-01T16:42:26+08:00"
reference: false
order: 7
layout: "course"
permalink: "/courses/probability-statistics/hypothesis-testing/"
course_page: true
doc_type: "note"
description: "概率与统计 · Hypothesis Testing - 假设检验"
excerpt: "概率与统计 · Hypothesis Testing - 假设检验"
---

{% raw %}

**假设检验**（hypothesis testing）是用样本数据判断是否支持某个假设的统计推断方法。它涉及两个互斥的（mutually exclusive）陈述：
- 原假设/零假设（Null Hypothesis）<span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>：默认的假定，比如没有效应/没有差异/没有关联，是现状假设（status quo assumption）。是需要强有力的证据才能推翻的陈述，错误地推翻它，往往会比不推翻造成更严重的后果。
- 备择假设（Alternative Hypothesis）<span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span>：通常是想证明的结论，比如存在效应/存在差异/存在关联。

被检验的都是 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，数据用来拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>（reject）或不拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>（fail to reject）


### 两类错误
{: #section-1 }


定义所有会让我们拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 的样本组成的集合为这个检验问题的 **拒绝域（Rejection Region, RR）**。样本属于拒绝域我们就拒绝，没落进去就不拒绝，那么有可能会犯两种错误：

|          | <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 为真                                              | <span class="course-math" data-tex="H_1" data-display="false"><code>H_1</code></span> 为真                                                   |
| -------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| 不拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> | 正确                                                    | 第 II 类错误<br>（Type II error）<br>假阴性（false negative），该拒绝却没拒绝 |
| 拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> | 第 I 类错误（Type I error）<br>假阳性（false positive），不该拒绝却拒绝了 | 正确                                                         |

对于一个具体问题，只可能犯其中一类错误，因为 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 是否为真是确定的。它们的错误率（error rate）：
- 第 I 类错误率 = <span class="course-math" data-tex="P(\mathbf{X} \in \mathrm{RR} \mid H_0 \text{ 为真})" data-display="false"><code>P(\mathbf{X} \in \mathrm{RR} \mid H_0 \text{ 为真})</code></span>
- 第 II 类错误率 = <span class="course-math" data-tex="P(\mathbf{X} \notin \mathrm{RR} \mid H_1 \text{ 为真})" data-display="false"><code>P(\mathbf{X} \notin \mathrm{RR} \mid H_1 \text{ 为真})</code></span>

例如这样一个问题：观测到的样本均值为 <span class="course-math" data-tex="\overline{x}" data-display="false"><code>\overline{x}</code></span>，设真正的总体均值为 <span class="course-math" data-tex="\mu _{X}=\mathrm{E}(X)" data-display="false"><code>\mu _{X}=\mathrm{E}(X)</code></span>。现在问，<span class="course-math" data-tex="\mu _{X}" data-display="false"><code>\mu _{X}</code></span> 是否大于 <span class="course-math" data-tex="8" data-display="false"><code>8</code></span>？可以据此写出假设：
<span class="course-math course-math-display" data-tex="H_0 : \mu_X \leq 8 \longleftrightarrow H_1 : \mu_X &gt; 8" data-display="true"><code>H_0 : \mu_X \leq 8 \longleftrightarrow H_1 : \mu_X &gt; 8</code></span>
那么拒绝域可以写成 <span class="course-math" data-tex="\{ \mathbf{X}: \overline{X}-8&gt;c \}" data-display="false"><code>\{ \mathbf{X}: \overline{X}-8&gt;c \}</code></span>，因为样本均值越大，越有可能拒绝零假设。
从图中可以发现，如果 <span class="course-math" data-tex="c" data-display="false"><code>c</code></span> 变大，那么更不容易错误地拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，第 I 类错误率就下降；但更容易错误地没有拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，第二类错误率就上升。因此不可能只通过改变 <span class="course-math" data-tex="c" data-display="false"><code>c</code></span> 来同时降低两种错误率。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Hypothesis%20Testing%20-%20%E5%81%87%E8%AE%BE%E6%A3%80%E9%AA%8C.webp' | relative_url }}{% raw %}" alt="Hypothesis Testing - 假设检验" width="361" height="169" loading="lazy" decoding="async">


### 显著性检验
{: #section-2 }


**定义（显著性检验）**
设 <span class="course-math" data-tex="X=(X_1,\dots,X_n)" data-display="false"><code>X=(X_1,\dots,X_n)</code></span> 是来自总体 <span class="course-math" data-tex="X\sim f(x;\theta_1,\dots,\theta_k)" data-display="false"><code>X\sim f(x;\theta_1,\dots,\theta_k)</code></span> 的简单随机样本（simple random sample）。
对检验问题 <span class="course-math" data-tex="H_0:\theta_l\in\Theta_{l0}\leftrightarrow H_1:\theta_l\in\Theta_{l1}" data-display="false"><code>H_0:\theta_l\in\Theta_{l0}\leftrightarrow H_1:\theta_l\in\Theta_{l1}</code></span> 和任意 <span class="course-math" data-tex="\alpha\in(0,1)" data-display="false"><code>\alpha\in(0,1)</code></span>，若一个检验的拒绝域 <span class="course-math" data-tex="\mathrm{RR}" data-display="false"><code>\mathrm{RR}</code></span> 满足
<span class="course-math course-math-display" data-tex="P_\theta(X\in \mathrm{RR})\leq\alpha,\ \forall\theta\in\boldsymbol{\Theta}\text{且}\theta_l\in\Theta_{l0}," data-display="true"><code>P_\theta(X\in \mathrm{RR})\leq\alpha,\ \forall\theta\in\boldsymbol{\Theta}\text{且}\theta_l\in\Theta_{l0},</code></span>
则称它为 <span class="course-math" data-tex="\theta_l" data-display="false"><code>\theta_l</code></span> 的**显著性水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的显著性检验**（significance test with significance level <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>），简称水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的检验（test with level <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>）。

这里 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 相当于可以接受的最大第 I 类错误率（<span class="course-math" data-tex="P(X\in \mathrm{RR}\mid H_{0} \text{ 为真})" data-display="false"><code>P(X\in \mathrm{RR}\mid H_{0} \text{ 为真})</code></span>）。让第一类错误率恰好等于 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>，就可以最小化第二类错误率。

例如上面那个问题（<span class="course-math" data-tex="H_{0}:\mu _{X}\leq8" data-display="false"><code>H_{0}:\mu _{X}\leq8</code></span>），拒绝域的形式为 <span class="course-math" data-tex="\{ \mathbf{X}: \overline{X}-8&gt;c \}" data-display="false"><code>\{ \mathbf{X}: \overline{X}-8&gt;c \}</code></span>。先考虑 <span class="course-math" data-tex="H_{0}^{*}:\mu _{X}=8" data-display="false"><code>H_{0}^{*}:\mu _{X}=8</code></span> 的情况，那么由 CLT，<span class="course-math" data-tex="\mu _{X}=8" data-display="false"><code>\mu _{X}=8</code></span> 时，有
<span class="course-math course-math-display" data-tex="\overline{X} \overset{\text{approx.}}{\sim} N\left(8, \frac{\sigma_X^2}{n}\right) \quad (H_0^* \text{ 下})" data-display="true"><code>\overline{X} \overset{\text{approx.}}{\sim} N\left(8, \frac{\sigma_X^2}{n}\right) \quad (H_0^* \text{ 下})</code></span>
于是，令第 I 类错误率等于 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>，得到
<span class="course-math course-math-display" data-tex="\alpha = P\left(\frac{\overline{X}-8}{\sigma_X/\sqrt{n}} &gt; \frac{c}{\sigma_X/\sqrt{n}}\right) \approx 1-\Phi\left(\frac{c}{\sigma_X/\sqrt{n}}\right)" data-display="true"><code>\alpha = P\left(\frac{\overline{X}-8}{\sigma_X/\sqrt{n}} &gt; \frac{c}{\sigma_X/\sqrt{n}}\right) \approx 1-\Phi\left(\frac{c}{\sigma_X/\sqrt{n}}\right)</code></span>
于是
<span class="course-math course-math-display" data-tex="\frac{c}{\sigma_X/\sqrt{n}} \approx z_\alpha \implies c \approx z_\alpha \frac{\sigma_X}{\sqrt{n}}" data-display="true"><code>\frac{c}{\sigma_X/\sqrt{n}} \approx z_\alpha \implies c \approx z_\alpha \frac{\sigma_X}{\sqrt{n}}</code></span>
回到 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，对于任意 <span class="course-math" data-tex="\mu _{X}\leq8" data-display="false"><code>\mu _{X}\leq8</code></span>，上面这个拒绝域也是水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的检验，这是因为，把 <span class="course-math" data-tex="\overline{X}-8" data-display="false"><code>\overline{X}-8</code></span> 写成 <span class="course-math" data-tex="(\overline{X}-\mu _{X})-(8-\mu _{X})" data-display="false"><code>(\overline{X}-\mu _{X})-(8-\mu _{X})</code></span>：
<span class="course-math course-math-display" data-tex="\begin{aligned}&#10;P\left(\frac{\overline{X}-8}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) &amp;= P\left(\frac{\overline{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha+\frac{8-\mu_X}{\sigma_X/\sqrt{n}}\right) \\&#10;&amp;\leq P\left(\frac{\overline{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) \approx \alpha&#10;\end{aligned}" data-display="true"><code>\begin{aligned}&#10;P\left(\frac{\overline{X}-8}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) &amp;= P\left(\frac{\overline{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha+\frac{8-\mu_X}{\sigma_X/\sqrt{n}}\right) \\&#10;&amp;\leq P\left(\frac{\overline{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) \approx \alpha&#10;\end{aligned}</code></span>
这里 <span class="course-math" data-tex="\sigma _{X}^{2}" data-display="false"><code>\sigma _{X}^{2}</code></span> 未知，可以用它的无偏相合估计 <span class="course-math" data-tex="S_{X}^{2}" data-display="false"><code>S_{X}^{2}</code></span> 来代替，于是拒绝域为
<span class="course-math course-math-display" data-tex="\mathrm{RR} = \left\{ \mathbf{X} \mid \frac{\overline{X} - 8}{S_X / \sqrt{n}} &gt; z_\alpha \right\}" data-display="true"><code>\mathrm{RR} = \left\{ \mathbf{X} \mid \frac{\overline{X} - 8}{S_X / \sqrt{n}} &gt; z_\alpha \right\}</code></span>
用这个拒绝域进行的检验，就是一个 **大样本检验（large sample test）**，称这里的 <span class="course-math" data-tex="\frac{\overline{X}-8}{S_{X} / \sqrt{n}}" data-display="false"><code>\frac{\overline{X}-8}{S_{X} / \sqrt{n}}</code></span> 为检验统计量（test statistic）。因此，对于本题：
- 如果代入样本数据与 <span class="course-math" data-tex="\alpha=0.05" data-display="false"><code>\alpha=0.05</code></span> 后，落在了拒绝域内，就可以拒绝（reject）原假设，结论写为：在显著性水平 <span class="course-math" data-tex="\alpha=0.05" data-display="false"><code>\alpha=0.05</code></span> 下，总体均值显著大于 8。（**…… is significantly greater than** 8 **at significance level <span class="course-math" data-tex="\alpha=0.05" data-display="false"><code>\alpha=0.05</code></span>**）
- 否则就是不拒绝（fail to reject）原假设，结论写为：在显著性水平 <span class="course-math" data-tex="0.05" data-display="false"><code>0.05</code></span> 下，没有足够证据表明总体均值显著大于 8。（**There is not enough evidence to show that** …… **is significantly greater than** 8 at significance level <span class="course-math" data-tex="\alpha=0.05" data-display="false"><code>\alpha=0.05</code></span>）

一般的，对于 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 是参数落在某个范围的，可以把它简化成参数**等于**最接近 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 的那个值，得到的拒绝域也是可用的。


### <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值和统计功效
{: #section-3 }


定义 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值（<span class="course-math" data-tex="p" data-display="false"><code>p</code></span>–value） = <span class="course-math" data-tex="P" data-display="false"><code>P</code></span>（观测到的数据，或更极端的数据 &#124; <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 为真），也就是“<span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 为真时，出现**至少这么反常**的结果有多难”。
<span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 越小，反对 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 的证据越强（stronger evidence against <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span>）。
一般的，可以这样定拒绝域：给定显著性水平 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>，若 **<span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值 <span class="course-math" data-tex="&lt;\alpha" data-display="false"><code>&lt;\alpha</code></span>，拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span>**；否则，不拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span>。

上面一直关心的是第 I 类错误率 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>。考虑 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 为真的情况，可以定义 **统计功效**（statistical power，简称 power），即 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 为真时正确地拒绝了 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 的概率：
<span class="course-math course-math-display" data-tex="\text{power}=P(X\in \mathrm{RR}\mid H_1\text{ 为真})=1-\beta" data-display="true"><code>\text{power}=P(X\in \mathrm{RR}\mid H_1\text{ 为真})=1-\beta</code></span>
这里 <span class="course-math" data-tex="\beta" data-display="false"><code>\beta</code></span> 就是第 II 类错误率。
影响功效的三个主要因素：
- **显著性水平 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>**（significance level）：<span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 越大，<span class="course-math" data-tex="\beta" data-display="false"><code>\beta</code></span> 越小，功效越高。
- **效应量**（effect size）：参数真值与 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 中的值相差多少。差得越大，越容易发现，功效越高。
- **样本量**（sample size）：样本越小，越容易受抽样误差（sampling error）影响，越难发现效应。


### 一般流程
{: #section-4 }


显著性检验的通用流程：
1. **写假设**（formulate the hypotheses）。根据实际问题写出 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 和 <span class="course-math" data-tex="H_1" data-display="false"><code>H_1</code></span>。
2. **选检验统计量 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span>**（choose a test statistic），并求出它在 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 下的分布。

从第 3 步开始，有两种等价的方法：
- 拒绝域（rejection region）
  - **第 3 步**：由 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 在 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 下的分布和 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>，确定拒绝域。
  - **第 4 步**：代入样本算出 <span class="course-math" data-tex="t_{\text{obs}}" data-display="false"><code>t_{\text{obs}}</code></span>，看它是否落入拒绝域，决定是否拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span>。
- <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值（p value）
  - **第 3 步**：代入样本算出 <span class="course-math" data-tex="t_{\text{obs}}" data-display="false"><code>t_{\text{obs}}</code></span>。
  - **第 4 步**：求出 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值，和 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 比较，决定是否拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span>。

选检验统计量的方法：对于参数 <span class="course-math" data-tex="\theta _{l}" data-display="false"><code>\theta _{l}</code></span> 的检验，设 <span class="course-math" data-tex="H_{0}: \theta _{l}=\theta _{l 0}" data-display="false"><code>H_{0}: \theta _{l}=\theta _{l 0}</code></span>，那么令
<span class="course-math course-math-display" data-tex="T = \frac{\hat{\theta}_l - \theta_{l0}}{\sigma(\hat{\theta}_l)}" data-display="true"><code>T = \frac{\hat{\theta}_l - \theta_{l0}}{\sigma(\hat{\theta}_l)}</code></span>
这里 <span class="course-math" data-tex="\theta _{l0}" data-display="false"><code>\theta _{l0}</code></span> 就是 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 中假设的 <span class="course-math" data-tex="\theta _{l}" data-display="false"><code>\theta _{l}</code></span> 的值，<span class="course-math" data-tex="\hat{\theta}_{l}" data-display="false"><code>\hat{\theta}_{l}</code></span> 是 <span class="course-math" data-tex="\theta _{l}" data-display="false"><code>\theta _{l}</code></span> 的无偏估计量，分母为标准误差，若 <span class="course-math" data-tex="\hat{\theta}_{l}" data-display="false"><code>\hat{\theta}_{l}</code></span> 的方差已知就直接用这个 <span class="course-math" data-tex="\sigma(\hat{\theta}_{l})" data-display="false"><code>\sigma(\hat{\theta}_{l})</code></span>，如果未知就用它的相合估计 <span class="course-math" data-tex="\hat{\sigma}(\hat{\theta}_{l})" data-display="false"><code>\hat{\sigma}(\hat{\theta}_{l})</code></span> 代替。
如果 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 可以求出精确分布（exact distribution）就用精确的，不能求出的话就用中心极限定理得到近似分布（approximate distribution），通常在 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 下近似为 <span class="course-math" data-tex="N(0,1)" data-display="false"><code>N(0,1)</code></span>。

<span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 的形式都是 <span class="course-math" data-tex="\theta _{l}=\theta _{l 0}" data-display="false"><code>\theta _{l}=\theta _{l 0}</code></span>。而依据 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 不同，分为以下三类情况：

| <span class="course-math" data-tex="H_1" data-display="false"><code>H_1</code></span>                  | 名称                    | 拒绝域                                  | <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值的定义                                                                  | <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值的计算式                                     |
| ---------------------- | --------------------- | ------------------------------------ | ------------------------------------------------------------------------- | --------------------------------------------- |
| <span class="course-math" data-tex="\theta &lt; \theta_0" data-display="false"><code>\theta &lt; \theta_0</code></span>    | one-sided, left-tail  | <span class="course-math" data-tex="\{T &lt; -z_\alpha\}" data-display="false"><code>\{T &lt; -z_\alpha\}</code></span>                  | <span class="course-math" data-tex="P(T &lt; t_{\mathrm{obs}} \mid H_0 \text{ 为真})" data-display="false"><code>P(T &lt; t_{\mathrm{obs}} \mid H_0 \text{ 为真})</code></span>                             | <span class="course-math" data-tex="\Phi(t_{\mathrm{obs}})" data-display="false"><code>\Phi(t_{\mathrm{obs}})</code></span>                      |
| <span class="course-math" data-tex="\theta &gt; \theta_0" data-display="false"><code>\theta &gt; \theta_0</code></span>    | one-sided, right-tail | <span class="course-math" data-tex="\{T &gt; z_\alpha\}" data-display="false"><code>\{T &gt; z_\alpha\}</code></span>                   | <span class="course-math" data-tex="P(T &gt; t_{\mathrm{obs}} \mid H_0 \text{ 为真})" data-display="false"><code>P(T &gt; t_{\mathrm{obs}} \mid H_0 \text{ 为真})</code></span>                             | <span class="course-math" data-tex="1 - \Phi(t_{\mathrm{obs}})" data-display="false"><code>1 - \Phi(t_{\mathrm{obs}})</code></span>                  |
| <span class="course-math" data-tex="\theta \neq \theta_0" data-display="false"><code>\theta \neq \theta_0</code></span> | two-sided             | <span class="course-math" data-tex="\{\lvert T \rvert &gt; z_{\alpha/2}\}" data-display="false"><code>\{\lvert T \rvert &gt; z_{\alpha/2}\}</code></span> | <span class="course-math" data-tex="P(\lvert T \rvert &gt; \lvert t_{\mathrm{obs}} \rvert \mid H_0 \text{ 为真})" data-display="false"><code>P(\lvert T \rvert &gt; \lvert t_{\mathrm{obs}} \rvert \mid H_0 \text{ 为真})</code></span> | <span class="course-math" data-tex="2[1 - \Phi(\lvert t_{\mathrm{obs}} \rvert)]" data-display="false"><code>2[1 - \Phi(\lvert t_{\mathrm{obs}} \rvert)]</code></span> |

也就是说，<span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 指向哪边，就看哪边的尾巴。

一些例题中的标准误差：
- 一个均值：标准误差是 <span class="course-math" data-tex="S/\sqrt{n}" data-display="false"><code>S/\sqrt{n}</code></span>。
- 两个均值之差：标准误差是 <span class="course-math" data-tex="\sqrt{S_X^2/n+S_Y^2/m}" data-display="false"><code>\sqrt{S_X^2/n+S_Y^2/m}</code></span>，方差相加。
- 两个比例之差：标准误差是 <span class="course-math" data-tex="\sqrt{{\hat{p}}_1(1-{\hat{p}}_1)/n_1+{\hat{p}}_2(1-{\hat{p}}_2)/n_2}" data-display="false"><code>\sqrt{{\hat{p}}_1(1-{\hat{p}}_1)/n_1+{\hat{p}}_2(1-{\hat{p}}_2)/n_2}</code></span>。


### 反解出需要的样本量
{: #section-5 }


考虑这样一个问题：厂家 A 承诺次品率（defective proportion）低于 2%。质检员想随机抽 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 个零件，在 5% 的显著性水平下做检验。假设真实的次品率其实是 2.5%，要让检验的功效（power）至少达到 0.90，样本量 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 需要多大？

设 <span class="course-math" data-tex="X" data-display="false"><code>X</code></span> 表示抽到的零件是否为次品，那么 <span class="course-math" data-tex="X\sim \mathrm{Bernoulli}(p)" data-display="false"><code>X\sim \mathrm{Bernoulli}(p)</code></span>，且 <span class="course-math" data-tex="\hat{p}=\overline{X}" data-display="false"><code>\hat{p}=\overline{X}</code></span> 是 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 的相合估计。这里的假设检验问题为：
<span class="course-math course-math-display" data-tex="H_{0}:p=0.02\leftrightarrow H_{1}:p&gt;0.02" data-display="true"><code>H_{0}:p=0.02\leftrightarrow H_{1}:p&gt;0.02</code></span>
首先算出 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 在 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 下（<span class="course-math" data-tex="p=0.02" data-display="false"><code>p=0.02</code></span>）的分布：
<span class="course-math course-math-display" data-tex="T= \frac{\hat{p}-0.02}{\sqrt{0.02\times0.98 / n}} \overset{\text{approx.}}{\sim} N(0,1)" data-display="true"><code>T= \frac{\hat{p}-0.02}{\sqrt{0.02\times0.98 / n}} \overset{\text{approx.}}{\sim} N(0,1)</code></span>
这是一个右边检验，拒绝域为 <span class="course-math" data-tex="T&gt;z_{\alpha}=1.645" data-display="false"><code>T&gt;z_{\alpha}=1.645</code></span>。

第二步是写出功效，注意功效是 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 为真时拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 的概率：
<span class="course-math course-math-display" data-tex="\mathrm{power} =P(T&gt;1.645 \mid p=0.025)" data-display="true"><code>\mathrm{power} =P(T&gt;1.645 \mid p=0.025)</code></span>
这里由于 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 为真（<span class="course-math" data-tex="p=0.025" data-display="false"><code>p=0.025</code></span>），<span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 不再近似服从于 <span class="course-math" data-tex="N(0,1)" data-display="false"><code>N(0,1)</code></span>！考虑 <span class="course-math" data-tex="\hat{p}" data-display="false"><code>\hat{p}</code></span> 的分布，由 CLT，这个均值会趋向于正态分布：
<span class="course-math course-math-display" data-tex="\hat{p} \overset{\text{approx.}}{\sim} N\left( p, \frac{p(1-p)}{n} \right)" data-display="true"><code>\hat{p} \overset{\text{approx.}}{\sim} N\left( p, \frac{p(1-p)}{n} \right)</code></span>
这里 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 本身的公式还是不变的，因为只能通过 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 来算 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span>，只是说 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 下，<span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 的分布变了。由于正态分布的线性变换仍然是正态分布，我们容易算出 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 下，新的正态分布的均值和方差：
<span class="course-math course-math-display" data-tex="\mu _{T}= \frac{E(\hat{p})-0.02}{\sqrt{0.02\times0.98 / n}}= \frac{0.025-0.02}{\sqrt{0.02\times0.98 / n}}" data-display="true"><code>\mu _{T}= \frac{E(\hat{p})-0.02}{\sqrt{0.02\times0.98 / n}}= \frac{0.025-0.02}{\sqrt{0.02\times0.98 / n}}</code></span>
<span class="course-math course-math-display" data-tex="\sigma _{T}^{2} = \frac{\mathrm{Var}(\hat{p})}{0.02\times0.98 / n} = \frac{0.025 \times0.975}{0.02 \times 0.98}" data-display="true"><code>\sigma _{T}^{2} = \frac{\mathrm{Var}(\hat{p})}{0.02\times0.98 / n} = \frac{0.025 \times0.975}{0.02 \times 0.98}</code></span>
于是在 <span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span> 下，<span class="course-math" data-tex="T\overset{\text{approx.}}{\sim}N(\mu _{T},\sigma _{T}^{2})" data-display="false"><code>T\overset{\text{approx.}}{\sim}N(\mu _{T},\sigma _{T}^{2})</code></span>。于是功效变为了
<span class="course-math course-math-display" data-tex="P(T&gt;1.645) \approx 1- \Phi \left(  \frac{1.645-\mu _{T}}{\sigma _{T}} \right) \geq 0.9" data-display="true"><code>P(T&gt;1.645) \approx 1- \Phi \left(  \frac{1.645-\mu _{T}}{\sigma _{T}} \right) \geq 0.9</code></span>
这个不等式只有 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 这一个未知数，最后就能解出 <span class="course-math" data-tex="n\geq7412" data-display="false"><code>n\geq7412</code></span>。

因此，求样本量一共有五步：写 <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 和拒绝域，写出 power，求**真值下** <span class="course-math" data-tex="T" data-display="false"><code>T</code></span> 的分布，重新标准化，解不等式并向上取整。

注意到，效应量（真值与 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 的差距）越小，要达到相同的功效，需要的样本越多。


### 与置信区间的关系
{: #section-6 }


置信区间（confidence interval, CI）和显著性检验很像，因为它们都依赖参数估计量的分布。对双边问题 <span class="course-math" data-tex="H_0:\theta=\theta_0\leftrightarrow H_1:\theta\neq\theta_0" data-display="false"><code>H_0:\theta=\theta_0\leftrightarrow H_1:\theta\neq\theta_0</code></span>，除了拒绝域和 <span class="course-math" data-tex="p" data-display="false"><code>p</code></span> 值，还有第三种办法：看 <span class="course-math" data-tex="\theta" data-display="false"><code>\theta</code></span> 的 <span class="course-math" data-tex="100(1-\alpha)\%" data-display="false"><code>100(1-\alpha)\%</code></span> 置信区间。
- 区间**包含**（contains）<span class="course-math" data-tex="\theta_0" data-display="false"><code>\theta_0</code></span>：水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的检验几乎总是不拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span>。
- 区间**不包含** <span class="course-math" data-tex="\theta_0" data-display="false"><code>\theta_0</code></span>：水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的检验几乎总是拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span>。

这是因为，不拒绝的条件：<span class="course-math" data-tex="\lvert T \rvert=\left\lvert \frac{\hat{\theta}-\theta_0}{\hat{\sigma}(\hat{\theta})} \right\rvert&lt;z_{\alpha/2}" data-display="false"><code>\lvert T \rvert=\left\lvert \frac{\hat{\theta}-\theta_0}{\hat{\sigma}(\hat{\theta})} \right\rvert&lt;z_{\alpha/2}</code></span>。把 <span class="course-math" data-tex="\theta_0" data-display="false"><code>\theta_0</code></span> 移到中间，就是 <span class="course-math" data-tex="\hat{\theta}-z_{\alpha/2}\hat{\sigma}(\hat{\theta})&lt;\theta_0&lt;\hat{\theta}+z_{\alpha/2}\hat{\sigma}(\hat{\theta})" data-display="false"><code>\hat{\theta}-z_{\alpha/2}\hat{\sigma}(\hat{\theta})&lt;\theta_0&lt;\hat{\theta}+z_{\alpha/2}\hat{\sigma}(\hat{\theta})</code></span>，正好是对应的大样本置信区间。


### 局限性
{: #section-7 }


1. 总会有错误率（第一类 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 和第二类 <span class="course-math" data-tex="\beta" data-display="false"><code>\beta</code></span>）
2. 统计显著（statistical significance）和实际显著（practical significance）是不同的。样本量足够大的时候，很微小的差异也可以被检测出来，但这个差异是否有实际意义还要由相关领域的专家来判断。
{% endraw %}
