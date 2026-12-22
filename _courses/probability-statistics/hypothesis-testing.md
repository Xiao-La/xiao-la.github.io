---
title: "Hypothesis Testing - 假设检验"
course_id: "probability-statistics"
course_title: "概率与统计"
section: ""
status: "updating"
created_at: "2026-12-16T21:09:32+08:00"
updated_at: "2026-12-22T12:10:52+08:00"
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
- 原假设/零假设（Null Hypothesis） <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>：默认的假定，比如没有效应/没有差异/没有关联，是现状假设（status quo assumption）。是需要强有力的证据才能推翻的陈述，错误地推翻它，往往会比不推翻造成更严重的后果。
- 备择假设（Alternative Hypothesis）<span class="course-math" data-tex="H_{1}" data-display="false"><code>H_{1}</code></span>：通常是想证明的结论，比如存在效应/存在差异/存在关联。

被检验的都是 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，数据用来拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> （reject） 或不拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>（fail to reject）


### 两类错误
{: #section-1 }


定义所有会让我们拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 的样本组成的集合为这个检验问题的 **拒绝域（Rejection Region, RR）**。样本属于拒绝域我们就拒绝，没落进去就不拒绝，那么有可能会犯两种错误：

|          | <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> 为真                                              | <span class="course-math" data-tex="H_1" data-display="false"><code>H_1</code></span> 为真                                                   |
| -------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| 不拒绝<span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> | 正确                                                    | 第 II 类错误<br>（Type II error）<br>假阴性（false negative），该拒绝却没拒绝 |
| 拒绝 <span class="course-math" data-tex="H_0" data-display="false"><code>H_0</code></span> | 第 I 类错误（Type I error）<br>假阳性（false positive），不该拒绝却拒绝了 | 正确                                                         |

对于一个具体问题，只可能犯其中一类错误，因为 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span> 是否为真是确定的。它们的错误率（error rate）：
- 第 I 类错误率 = <span class="course-math" data-tex="P(\boldsymbol{X} \in RR \mid H_0 \text{ 为真})" data-display="false"><code>P(\boldsymbol{X} \in RR \mid H_0 \text{ 为真})</code></span>
- 第 II 类错误率 = <span class="course-math" data-tex="P(\boldsymbol{X} \notin RR \mid H_1 \text{ 为真})" data-display="false"><code>P(\boldsymbol{X} \notin RR \mid H_1 \text{ 为真})</code></span>

例如这样一个问题：观测到的样本均值为 <span class="course-math" data-tex="\overline{x}" data-display="false"><code>\overline{x}</code></span>，设真正的总体均值为 <span class="course-math" data-tex="\mu _{X}=\mathrm{E}(X)" data-display="false"><code>\mu _{X}=\mathrm{E}(X)</code></span>。现在问，<span class="course-math" data-tex="\mu _{X}" data-display="false"><code>\mu _{X}</code></span> 是否大于 <span class="course-math" data-tex="8" data-display="false"><code>8</code></span>？可以据此写出假设：
<span class="course-math course-math-display" data-tex="H_0 : \mu_X \le 8 \longleftrightarrow H_1 : \mu_X &gt; 8" data-display="true"><code>H_0 : \mu_X \le 8 \longleftrightarrow H_1 : \mu_X &gt; 8</code></span>
那么拒绝域可以写成 <span class="course-math" data-tex="\{ \boldsymbol{X}: \overline{X}-8&gt;c \}" data-display="false"><code>\{ \boldsymbol{X}: \overline{X}-8&gt;c \}</code></span>，因为样本均值越大，越有可能拒绝零假设。
从图中可以发现，如果 <span class="course-math" data-tex="c" data-display="false"><code>c</code></span> 变大，那么更不容易错误地拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，第 I 类错误率就下降；但更容易错误地没有拒绝 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，第二类错误率就上升。因此不可能只通过改变 <span class="course-math" data-tex="c" data-display="false"><code>c</code></span> 来同时降低两种错误率。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Hypothesis%20Testing%20-%20%E5%81%87%E8%AE%BE%E6%A3%80%E9%AA%8C.webp' | relative_url }}{% raw %}" alt="Hypothesis Testing - 假设检验" width="361" height="169" loading="lazy" decoding="async">

### 显著性检验
{: #section-2 }


**定义（显著性检验）**　
设 <span class="course-math" data-tex="X=(X_1,\ldots,X_n)" data-display="false"><code>X=(X_1,\ldots,X_n)</code></span> 是来自总体 <span class="course-math" data-tex="X\sim f(x;\theta_1,\ldots,\theta_k)" data-display="false"><code>X\sim f(x;\theta_1,\ldots,\theta_k)</code></span> 的简单随机样本（simple random sample）。
对检验问题 <span class="course-math" data-tex="H_0:\theta_l\in\Theta_{l0}\leftrightarrow H_1:\theta_l\in\Theta_{l1}" data-display="false"><code>H_0:\theta_l\in\Theta_{l0}\leftrightarrow H_1:\theta_l\in\Theta_{l1}</code></span> 和任意 <span class="course-math" data-tex="\alpha\in(0,1)" data-display="false"><code>\alpha\in(0,1)</code></span>，若一个检验的拒绝域 <span class="course-math" data-tex="RR" data-display="false"><code>RR</code></span> 满足
<span class="course-math course-math-display" data-tex="P_\theta(X\in RR)\le\alpha,\ \forall\theta\in\mathbf{\Theta}\text{且}\theta_l\in\Theta_{l0}," data-display="true"><code>P_\theta(X\in RR)\le\alpha,\ \forall\theta\in\mathbf{\Theta}\text{且}\theta_l\in\Theta_{l0},</code></span>
则称它为 <span class="course-math" data-tex="\theta_l" data-display="false"><code>\theta_l</code></span> 的**显著性水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的显著性检验**（significance test with significance level <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>），简称水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的检验（test with level <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>）。

这里 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 相当于可以接受的最大第 I 类错误率（<span class="course-math" data-tex="P(X\in RR\mid H_{0} \text{ 为真})" data-display="false"><code>P(X\in RR\mid H_{0} \text{ 为真})</code></span>）。让第一类错误率恰好等于 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>，就可以最小化第二类错误率。

例如上面那个问题（<span class="course-math" data-tex="H_{0}:\mu _{X}\leq8" data-display="false"><code>H_{0}:\mu _{X}\leq8</code></span>），拒绝域的形式为 <span class="course-math" data-tex="\{ \boldsymbol{X}: \overline{X}-8&gt;c \}" data-display="false"><code>\{ \boldsymbol{X}: \overline{X}-8&gt;c \}</code></span>。先考虑 <span class="course-math" data-tex="H_{0}^{*}:\mu _{X}=8" data-display="false"><code>H_{0}^{*}:\mu _{X}=8</code></span> 的情况，那么由 CLT，<span class="course-math" data-tex="\mu _{X}=8" data-display="false"><code>\mu _{X}=8</code></span> 时，有
<span class="course-math course-math-display" data-tex="\bar{X} \overset{\text{approx.}}{\sim} N\left(8, \frac{\sigma_X^2}{n}\right) \quad (H_0^* \text{ 下})" data-display="true"><code>\bar{X} \overset{\text{approx.}}{\sim} N\left(8, \frac{\sigma_X^2}{n}\right) \quad (H_0^* \text{ 下})</code></span>
于是，令第 I 类错误率等于 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span>，得到
<span class="course-math course-math-display" data-tex="\alpha = P\left(\frac{\bar{X}-8}{\sigma_X/\sqrt{n}} &gt; \frac{c}{\sigma_X/\sqrt{n}}\right) \approx 1-\Phi\left(\frac{c}{\sigma_X/\sqrt{n}}\right)" data-display="true"><code>\alpha = P\left(\frac{\bar{X}-8}{\sigma_X/\sqrt{n}} &gt; \frac{c}{\sigma_X/\sqrt{n}}\right) \approx 1-\Phi\left(\frac{c}{\sigma_X/\sqrt{n}}\right)</code></span>
于是
<span class="course-math course-math-display" data-tex="\frac{c}{\sigma_X/\sqrt{n}} \approx z_\alpha \quad \Rightarrow \quad c \approx z_\alpha \frac{\sigma_X}{\sqrt{n}}" data-display="true"><code>\frac{c}{\sigma_X/\sqrt{n}} \approx z_\alpha \quad \Rightarrow \quad c \approx z_\alpha \frac{\sigma_X}{\sqrt{n}}</code></span>
回到 <span class="course-math" data-tex="H_{0}" data-display="false"><code>H_{0}</code></span>，对于任意 <span class="course-math" data-tex="\mu _{X}\leq8" data-display="false"><code>\mu _{X}\leq8</code></span>，上面这个拒绝域也是水平为 <span class="course-math" data-tex="\alpha" data-display="false"><code>\alpha</code></span> 的检验，这是因为，把 <span class="course-math" data-tex="\overline{X}-8" data-display="false"><code>\overline{X}-8</code></span> 写成 <span class="course-math" data-tex="(\overline{X}-\mu _{X})-(8-\mu _{X})" data-display="false"><code>(\overline{X}-\mu _{X})-(8-\mu _{X})</code></span>：
<span class="course-math course-math-display" data-tex="\begin{aligned}&#10;P\left(\frac{\bar{X}-8}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) &amp;= P\left(\frac{\bar{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha+\frac{8-\mu_X}{\sigma_X/\sqrt{n}}\right) \\&#10;&amp;\le P\left(\frac{\bar{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) \approx \alpha&#10;\end{aligned}" data-display="true"><code>\begin{aligned}&#10;P\left(\frac{\bar{X}-8}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) &amp;= P\left(\frac{\bar{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha+\frac{8-\mu_X}{\sigma_X/\sqrt{n}}\right) \\&#10;&amp;\le P\left(\frac{\bar{X}-\mu_X}{\sigma_X/\sqrt{n}}&gt;z_\alpha\right) \approx \alpha&#10;\end{aligned}</code></span>
{% endraw %}
