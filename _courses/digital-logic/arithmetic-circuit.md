---
title: "Arithmetic Circuit - 算术电路"
course_id: "digital-logic"
course_title: "数字逻辑"
section: ""
status: "completed"
created_at: "2026-12-08T14:16:45+08:00"
updated_at: "2026-12-16T17:56:28+08:00"
reference: false
order: 7
layout: "course"
permalink: "/courses/digital-logic/arithmetic-circuit/"
course_page: true
doc_type: "note"
description: "数字逻辑 · Arithmetic Circuit - 算术电路"
excerpt: "数字逻辑 · Arithmetic Circuit - 算术电路"
---

{% raw %}


## 加法器
{: #section-1 }


**半加器（Half Adder）：** 一个组合电路，计算两个比特的和。
- 输入：<span class="course-math" data-tex="x,y" data-display="false"><code>x,y</code></span>
- 输出：<span class="course-math" data-tex="C" data-display="false"><code>C</code></span> (carry), <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> (sum)
- 那么 <span class="course-math" data-tex="S=x&#x27;y+xy&#x27;=x\oplus y, C=xy" data-display="false"><code>S=x&#x27;y+xy&#x27;=x\oplus y, C=xy</code></span>

**全加器（Full Adder）：** 一个组合电路，计算被加数（augend bit），加数（addend bit）和进位（carry bit）一共三个比特的和。
- 输入：<span class="course-math" data-tex="x,y,z" data-display="false"><code>x,y,z</code></span>
- 输出：<span class="course-math" data-tex="C" data-display="false"><code>C</code></span> (carry), <span class="course-math" data-tex="S" data-display="false"><code>S</code></span> (sum)
- 那么 <span class="course-math" data-tex="S=x&#x27;y&#x27;z+x&#x27;yz&#x27;+xy&#x27;z&#x27;+xyz= x\oplus y\oplus z,C=xy+xz+yz" data-display="false"><code>S=x&#x27;y&#x27;z+x&#x27;yz&#x27;+xy&#x27;z&#x27;+xyz= x\oplus y\oplus z,C=xy+xz+yz</code></span>
- 也可以用两个半加器+一个 OR GATE 实现：

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路" width="334" height="170" loading="lazy" decoding="async">**Ripple-Carry-Adder：** 不断把进位传递到下个 Full Adder。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-1.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-1" width="435" height="114" loading="lazy" decoding="async">由于这个 Carry Chain，必须等到前一个进位计算出来，再算下一位，所以有 <span class="course-math" data-tex="T=O(n)" data-display="false"><code>T=O(n)</code></span>。
如果能够从初始态直接算出每一位是否有进位，那就会快很多，这就是 Carry Lookahead Adder。
- 定义 Carry-generate <span class="course-math" data-tex="G_{i}=A_{i}\cdot B_{i}" data-display="false"><code>G_{i}=A_{i}\cdot B_{i}</code></span>，表示这一位的加数本身会不会产生进位
- 定义 Carry-propagate <span class="course-math" data-tex="P_{i}=A_{i}\oplus B_{i}" data-display="false"><code>P_{i}=A_{i}\oplus B_{i}</code></span> 或 <span class="course-math" data-tex="P_{i}=A_{i}+B_{i}" data-display="false"><code>P_{i}=A_{i}+B_{i}</code></span>，表示如果前一位有给到进位，那会不会传播到下一位
- 那么有 <span class="course-math" data-tex="C_{i+1}=G_{i}+P_{i}C_{i}" data-display="false"><code>C_{i+1}=G_{i}+P_{i}C_{i}</code></span>；取 <span class="course-math" data-tex="P_{i}=A_{i}\oplus B_{i}" data-display="false"><code>P_{i}=A_{i}\oplus B_{i}</code></span> 时，还有 <span class="course-math" data-tex="S_{i}=P_{i}\oplus C_{i}" data-display="false"><code>S_{i}=P_{i}\oplus C_{i}</code></span>。
- 于是：
  - <span class="course-math" data-tex="C_{0}" data-display="false"><code>C_{0}</code></span> 为 input carry
  - <span class="course-math" data-tex="C_{1}=G_{0}+P_{0}C_{0}" data-display="false"><code>C_{1}=G_{0}+P_{0}C_{0}</code></span>
  - <span class="course-math" data-tex="C_{2}=G_{1}+P_{1}C_{1}=G_{1}+P_{1}G_{0}+P_{1}P_{0}C_{0}" data-display="false"><code>C_{2}=G_{1}+P_{1}C_{1}=G_{1}+P_{1}G_{0}+P_{1}P_{0}C_{0}</code></span>
  - <span class="course-math" data-tex="C_{3}=G_{2}+P_{2}C_{2}=G_{2}+P_{2}G_{1}+P_{2}P_{1}G_{0}+P_{2}P_{1}P_{0}C_{0}" data-display="false"><code>C_{3}=G_{2}+P_{2}C_{2}=G_{2}+P_{2}G_{1}+P_{2}P_{1}G_{0}+P_{2}P_{1}P_{0}C_{0}</code></span>
  - <span class="course-math" data-tex="\dots" data-display="false"><code>\dots</code></span>
- 于是可以直接从初始态算出每一位的进位。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-2.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-2" width="404" height="242" loading="lazy" decoding="async">
**加/减法器（Subtractor）：** 减法就是取 2's complement 再加。具体来说，可以用一个 control bit <span class="course-math" data-tex="M" data-display="false"><code>M</code></span>，当 <span class="course-math" data-tex="M=0" data-display="false"><code>M=0</code></span> 时，就是正常的加法器；当 <span class="course-math" data-tex="M=1" data-display="false"><code>M=1</code></span> 时，就是减法器，把它作为 <span class="course-math" data-tex="C_{0}" data-display="false"><code>C_{0}</code></span>，且让它异或上 <span class="course-math" data-tex="B" data-display="false"><code>B</code></span> 的每一位以取反。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-3.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-3" width="337" height="158" loading="lazy" decoding="async">这里 Overflow（溢出）指的是，<span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 位的加法的结果必须要用 <span class="course-math" data-tex="n+1" data-display="false"><code>n+1</code></span> 位才能正确表示。
- 对于无符号数，只要有进位，就说明产生了溢出。
- 对于有符号数（2's complement 表示的数）：有两种情况，一种是两个负数相加，却变成了正数；或者两个正数相加，却变成了负数。这两种情况可以用最后一位和倒数第二位的进位异或起来判断，见这两个例子：

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-4.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-4" width="400" height="95" loading="lazy" decoding="async">
**Serial Adder（时间换空间）：** 加数和被加数存在两个寄存器 <span class="course-math" data-tex="A,B" data-display="false"><code>A,B</code></span> 里，然后一位一位送到一个全加器里面，全加器一位一位吐出答案（下面是吐回 <span class="course-math" data-tex="A" data-display="false"><code>A</code></span> 里面），每一位的进位用一个 FF 来存。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-5.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-5" width="304" height="250" loading="lazy" decoding="async">它计算的一个例子：<span class="course-math" data-tex="0101+0111=1100" data-display="false"><code>0101+0111=1100</code></span>，各位进位依次为 <span class="course-math" data-tex="1110" data-display="false"><code>1110</code></span>。

| T | Register A(x) | Register B(y) | z(<span class="course-math" data-tex="C_{\text{in}}" data-display="false"><code>C_{\text{in}}</code></span>) | S | Q(<span class="course-math" data-tex="C_{\text{out}}" data-display="false"><code>C_{\text{out}}</code></span>) |
| --- | --- | --- | --- | --- | --- |
| 0 | 0101 | 0111 | 0 | 0 | 1 |
| 1 | 0010 | 0011 | 1 | 0 | 1 |
| 2 | 0001 | 0001 | 1 | 1 | 1 |
| 3 | 1000 | 0000 | 1 | 1 | 0 |
| 4 | **1100** | 0000 | 0 | 0 | 0 |

最后寄存器 A 里就是和 <span class="course-math" data-tex="1100" data-display="false"><code>1100</code></span>。
**Decimal Adder（BCD）：** 用 一些 4 位二进制加法器来实现，主要问题是当结果大于 9 的时候，还要额外加 6（也就是模 16 意义下的减 10）。可以列一个真值表（是否需要加 6 与二进制加法结果 <span class="course-math" data-tex="K,Z_{8}Z_{4}Z_{2}Z_{1}" data-display="false"><code>K,Z_{8}Z_{4}Z_{2}Z_{1}</code></span> 的关系），用卡诺图就得到了是否需要加 6 的结果，也就是十进制加法进位： <span class="course-math" data-tex="C_{out}=K+Z_{8}Z_{4}+Z_{8}Z_{2}" data-display="false"><code>C_{out}=K+Z_{8}Z_{4}+Z_{8}Z_{2}</code></span>，其中 <span class="course-math" data-tex="K" data-display="false"><code>K</code></span> 为二进制加法的进位。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-7.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-7" width="400" height="386" loading="lazy" decoding="async">

## 乘法器
{: #section-2 }


一种特殊的乘法器：相当于列竖式，先产生 partial product，再加起来。
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-8.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-8" width="400" height="162" loading="lazy" decoding="async">2-bit x 2-bit<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-9.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-9" width="400" height="354" loading="lazy" decoding="async">4-bit x 3-bit<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Arithmetic%20Circuit%20-%20%E7%AE%97%E6%9C%AF%E7%94%B5%E8%B7%AF-10.webp' | relative_url }}{% raw %}" alt="Arithmetic Circuit - 算术电路-10" width="400" height="248" loading="lazy" decoding="async">

## Other Arithmetic Functions
{: #section-3 }


Reduction：例如加减乘除常量，就是把原来的加法器/减法器等中的某些信号换成常量，然后做 contraction（去掉此时不必要的 Gate）

位扩展：
- Zero Extension
    - 01110101 filled to 16 bits: 0000000001110101 `{{8{0}}, 01110101}`
    - 11110101 filled to 16 bits: 0000000011110101 `{{8{0}}, 11110101}`
- Sign Extension: copies the MSB of the operand into the new positions
    - 01110101 extended to 16 bits: 0000000001110101 `{{8{a7}}, a7, 1110101}`
    - 11110101 extended to 16 bits: 1111111111110101 `{{8{a7}}, a7, 1110101}`
{% endraw %}
