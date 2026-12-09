---
title: "Wave-1"
course_id: "references"
course_title: "补充材料"
section: ""
status: "reference"
created_at: "2025-11-26T12:05:55+08:00"
updated_at: "2026-12-09T16:46:15+08:00"
reference: true
layout: "course"
permalink: "/courses/references/wave-1/"
course_page: true
doc_type: "note"
description: "补充材料 · Wave-1"
excerpt: "补充材料 · Wave-1"
---

{% raw %}
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Wave-2-diagram.webp' | relative_url }}{% raw %}" alt="Wave-2-diagram" width="547" height="103" loading="lazy" decoding="async">

取弦上一小段 <span class="course-math" data-tex="\Delta x" data-display="false"><code>\Delta x</code></span>，竖直方向的合力为
<span class="course-math course-math-display" data-tex="F_{\text{net},y}=\tau\sin\theta_{2}-\tau\sin\theta_{1}" data-display="true"><code>F_{\text{net},y}=\tau\sin\theta_{2}-\tau\sin\theta_{1}</code></span>
小角度时 <span class="course-math" data-tex="\sin\theta\approx\theta\approx\tan\theta=S" data-display="false"><code>\sin\theta\approx\theta\approx\tan\theta=S</code></span>，其中斜率 <span class="course-math" data-tex="S=\frac{\partial y}{\partial x}" data-display="false"><code>S=\frac{\partial y}{\partial x}</code></span>，于是
<span class="course-math course-math-display" data-tex="F_{\text{net},y}\approx\tau(S_{2}-S_{1})=\tau\Delta S" data-display="true"><code>F_{\text{net},y}\approx\tau(S_{2}-S_{1})=\tau\Delta S</code></span>
又 <span class="course-math" data-tex="\Delta m=\mu\Delta x" data-display="false"><code>\Delta m=\mu\Delta x</code></span>，<span class="course-math" data-tex="a_{y}=\frac{\partial^{2}y}{\partial t^{2}}" data-display="false"><code>a_{y}=\frac{\partial^{2}y}{\partial t^{2}}</code></span>，由牛顿第二定律 <span class="course-math" data-tex="F_{\text{net},y}=(\Delta m)a_{y}" data-display="false"><code>F_{\text{net},y}=(\Delta m)a_{y}</code></span>：
<span class="course-math course-math-display" data-tex="\tau\Delta S=\mu\Delta x \frac{\partial^{2}y}{\partial t^{2}}" data-display="true"><code>\tau\Delta S=\mu\Delta x \frac{\partial^{2}y}{\partial t^{2}}</code></span>
<span class="course-math course-math-display" data-tex="\lim_{ \Delta x \to 0 } \frac{\Delta S}{\Delta x}=\frac{\partial^{2}y}{\partial x^{2}}=\frac{1}{\tau / \mu} \frac{\partial^{2}y}{\partial t^{2}}=\frac{1}{v^{2}} \frac{\partial^{2}y}{\partial t^{2}},\quad v=\sqrt{ \frac{\tau}{\mu} }" data-display="true"><code>\lim_{ \Delta x \to 0 } \frac{\Delta S}{\Delta x}=\frac{\partial^{2}y}{\partial x^{2}}=\frac{1}{\tau / \mu} \frac{\partial^{2}y}{\partial t^{2}}=\frac{1}{v^{2}} \frac{\partial^{2}y}{\partial t^{2}},\quad v=\sqrt{ \frac{\tau}{\mu} }</code></span>
{% endraw %}
