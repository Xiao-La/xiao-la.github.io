---
title: "Memory - 内存"
course_id: "digital-logic"
course_title: "数字逻辑"
section: ""
status: "completed"
created_at: "2026-12-15T14:26:28+08:00"
updated_at: "2027-01-01T16:36:19+08:00"
reference: false
ai: true
order: 8
layout: "course"
permalink: "/courses/digital-logic/memory/"
course_page: true
doc_type: "note"
description: "数字逻辑 · Memory - 内存"
excerpt: "数字逻辑 · Memory - 内存"
---

{% raw %}

RAM: Random-Access Memory (Volatile)，访问任意位置所需的时间都相同
ROM: Read-Only Memory (Nonvolatile)


## RAM
{: #section-1 }


<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98.webp' | relative_url }}{% raw %}" alt="Memory - 内存" width="409" height="262" loading="lazy" decoding="async">Memory Content Array：一个地址为 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> bit 的内存有 <span class="course-math" data-tex="2^{k}" data-display="false"><code>2^{k}</code></span> 词（depth），每个词 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> bit
- 可以写成（depth=<span class="course-math" data-tex="2^{k}" data-display="false"><code>2^{k}</code></span>） x (width=<span class="course-math" data-tex="n" data-display="false"><code>n</code></span>) memory 比如 1024x16 memory

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-1.webp' | relative_url }}{% raw %}" alt="Memory - 内存-1" width="720" height="316" loading="lazy" decoding="async">
Static RAM & Dynamic RAM

| 对比维度  | SRAM（静态 RAM）                                      | DRAM（动态 RAM）                     |
| ----- | ------------------------------------------------- | -------------------------------- |
| 晶体管构成 | 6 个晶体管（6T）：交叉耦合反相器作锁存器（4T）+ 输入与门和输出驱动各 1 个晶体管（2T） | 1 个晶体管 + 1 个电容（1T1C）：用电容存电荷代替锁存器 |
| 刷新要求  | 无需刷新（不断电即保持）                                      | 需周期性刷新（读出再写回，补偿电容漏电）             |
| 密度与成本 | 面积大、密度低、成本高、速度快                                   | 密度高（约 4 倍于 SRAM）、成本低         |

- **写操作**：① 地址线送二进制地址 <span class="course-math" data-tex="\to" data-display="false"><code>\to</code></span> ② 数据输入线送数据 <span class="course-math" data-tex="\to" data-display="false"><code>\to</code></span> ③ 激活写控制（`0`）。
- **读操作**：① 地址线送二进制地址 <span class="course-math" data-tex="\to" data-display="false"><code>\to</code></span> ② 激活读控制（`1`）。

| Memory Enable（使能/片选） | Read/Write | Memory Operation              |
| :------------------: | :--------: | ----------------------------- |
|         `0`          |    `X`     | None（无操作）                     |
|         `1`          |    `0`     | Write to selected word（写选中字）  |
|         `1`          |    `1`     | Read from selected word（读选中字） |

**读写时序**
- **存取时间（access time）**：选中一个字并把它读出来所需的时间。
- **写周期时间（write cycle time）**：完成一次写操作所需的时间。
- 写入时，先等地址稳定，再激活控制信号，并保持足够长的时间；控制信号撤销后，地址和数据还要再稳定一小段时间。

例如：
- 已知 CPU 时钟频率 <span class="course-math" data-tex="f = 50\,\mathrm{MHz} \implies" data-display="false"><code>f = 50\,\mathrm{MHz} \implies</code></span> 时钟周期 <span class="course-math" data-tex="T_{\text{clk}} = \dfrac{1}{50\times 10^6} = 20\,\mathrm{ns}" data-display="false"><code>T_{\text{clk}} = \dfrac{1}{50\times 10^6} = 20\,\mathrm{ns}</code></span>；
- 已知存储器存取时间与写周期时间均为 <span class="course-math" data-tex="50\,\mathrm{ns}" data-display="false"><code>50\,\mathrm{ns}</code></span>；
- 因为 <span class="course-math" data-tex="50\,\mathrm{ns} / 20\,\mathrm{ns} = 2.5" data-display="false"><code>50\,\mathrm{ns} / 20\,\mathrm{ns} = 2.5</code></span> 个周期，故每次读写至少需分配 **3 个 CPU 时钟周期**（<span class="course-math" data-tex="T_1, T_2, T_3" data-display="false"><code>T_1, T_2, T_3</code></span>，共 <span class="course-math" data-tex="60\,\mathrm{ns}" data-display="false"><code>60\,\mathrm{ns}</code></span>）。<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-2.webp' | relative_url }}{% raw %}" alt="Memory - 内存-2" width="776" height="318" loading="lazy" decoding="async"><img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-3.webp' | relative_url }}{% raw %}" alt="Memory - 内存-3" width="492" height="290" loading="lazy" decoding="async">


## 存储器译码
{: #section-2 }



### Memory Unit and Internal Construction（内部组成）
{: #section-3 }


容量为 <span class="course-math" data-tex="m \times n" data-display="false"><code>m \times n</code></span>（<span class="course-math" data-tex="m = 2^k" data-display="false"><code>m = 2^k</code></span>）的 RAM 由两部分构成：

1. **存储部分**：<span class="course-math" data-tex="m \times n" data-display="false"><code>m \times n</code></span> 个二进制存储元（BC）；
2. **译码与外围电路**：<span class="course-math" data-tex="k\text{-to-}2^k" data-display="false"><code>k\text{-to-}2^k</code></span> 译码器（将地址译为字线 Word line）、`Read/Write` 控制线、数据输入/输出线。

例如，这是一个 4x4 RAM：<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-4.webp' | relative_url }}{% raw %}" alt="Memory - 内存-4" width="636" height="363" loading="lazy" decoding="async">


### Coincident Decoding（二维重合译码）
{: #section-4 }


- **目的**：将存储阵列尽量排成**正方形**，把 <span class="course-math" data-tex="k" data-display="false"><code>k</code></span> 位地址拆成行地址 <span class="course-math" data-tex="X" data-display="false"><code>X</code></span>（高 <span class="course-math" data-tex="k/2" data-display="false"><code>k/2</code></span> 位）和列地址 <span class="course-math" data-tex="Y" data-display="false"><code>Y</code></span>（低 <span class="course-math" data-tex="k/2" data-display="false"><code>k/2</code></span> 位），用两个小译码器替代一个大译码器，**大幅降低译码电路复杂度并缩短存储周期**。
- **1K 字存储器对比算例**：
  - **一维译码**（1 个 <span class="course-math" data-tex="10\text{-to-}1024" data-display="false"><code>10\text{-to-}1024</code></span> 译码器）：需要 **<span class="course-math" data-tex="1024" data-display="false"><code>1024</code></span> 个 <span class="course-math" data-tex="10" data-display="false"><code>10</code></span> 输入与门**。
  - **二维重合译码**（2 个 <span class="course-math" data-tex="5\text{-to-}32" data-display="false"><code>5\text{-to-}32</code></span> 译码器）：仅需 **<span class="course-math" data-tex="2 \times 32 = 64" data-display="false"><code>2 \times 32 = 64</code></span> 个 <span class="course-math" data-tex="5" data-display="false"><code>5</code></span> 输入与门**。32 行与 32 列交叉共 <span class="course-math" data-tex="32 \times 32 = 1024" data-display="false"><code>32 \times 32 = 1024</code></span> 个字，每个字由唯一的行线与列线重合选中。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-5.webp' | relative_url }}{% raw %}" alt="Memory - 内存-5" width="425" height="321" loading="lazy" decoding="async">这里的交点处就是一个 AND gate，接到一个 word 上。


## ROM
{: #section-5 }


<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-6.webp' | relative_url }}{% raw %}" alt="Memory - 内存-6" width="502" height="119" loading="lazy" decoding="async">
只需要根据地址得到输出即可。实现：**ROM Programming（ROM 熔丝编程）**
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-7.webp' | relative_url }}{% raw %}" alt="Memory - 内存-7" width="461" height="284" loading="lazy" decoding="async">
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-8.webp' | relative_url }}{% raw %}" alt="Memory - 内存-8" width="479" height="289" loading="lazy" decoding="async">
- **PROM 熔丝规则**：
  - `close [1]`：熔丝闭合保留（图中标 **`×`**），连通高电平信号，输出 `1`；
  - `open [0]`：施加高压脉冲熔断熔丝（图中留白），下拉/接地，输出 `0`。

| 地址  | 输入 <span class="course-math" data-tex="I_4I_3I_2I_1I_0" data-display="false"><code>I_4I_3I_2I_1I_0</code></span> | 输出 <span class="course-math" data-tex="A_7A_6A_5A_4A_3A_2A_1A_0" data-display="false"><code>A_7A_6A_5A_4A_3A_2A_1A_0</code></span> | 对应行打 <span class="course-math" data-tex="\times" data-display="false"><code>\times</code></span> 的输出列        |
| --- | -------------------- | ----------------------------- | ------------------------- |
| 0   | <span class="course-math" data-tex="00000" data-display="false"><code>00000</code></span>              | <span class="course-math" data-tex="10110110" data-display="false"><code>10110110</code></span>                    | <span class="course-math" data-tex="A_7, A_5, A_4, A_2, A_1" data-display="false"><code>A_7, A_5, A_4, A_2, A_1</code></span> |
| 1   | <span class="course-math" data-tex="00001" data-display="false"><code>00001</code></span>              | <span class="course-math" data-tex="00011101" data-display="false"><code>00011101</code></span>                    | <span class="course-math" data-tex="A_4, A_3, A_2, A_0" data-display="false"><code>A_4, A_3, A_2, A_0</code></span>      |
| 2   | <span class="course-math" data-tex="00010" data-display="false"><code>00010</code></span>              | <span class="course-math" data-tex="11000101" data-display="false"><code>11000101</code></span>                    | <span class="course-math" data-tex="A_7, A_6, A_2, A_0" data-display="false"><code>A_7, A_6, A_2, A_0</code></span>      |
| 3   | <span class="course-math" data-tex="00011" data-display="false"><code>00011</code></span>              | <span class="course-math" data-tex="10110010" data-display="false"><code>10110010</code></span>                    | <span class="course-math" data-tex="A_7, A_5, A_4, A_1" data-display="false"><code>A_7, A_5, A_4, A_1</code></span>      |
| 28  | <span class="course-math" data-tex="11100" data-display="false"><code>11100</code></span>              | <span class="course-math" data-tex="00001001" data-display="false"><code>00001001</code></span>                    | <span class="course-math" data-tex="A_3, A_0" data-display="false"><code>A_3, A_0</code></span>                |
| 29  | <span class="course-math" data-tex="11101" data-display="false"><code>11101</code></span>              | <span class="course-math" data-tex="11100010" data-display="false"><code>11100010</code></span>                    | <span class="course-math" data-tex="A_7, A_6, A_5, A_1" data-display="false"><code>A_7, A_6, A_5, A_1</code></span>      |
| 30  | <span class="course-math" data-tex="11110" data-display="false"><code>11110</code></span>              | <span class="course-math" data-tex="01001010" data-display="false"><code>01001010</code></span>                    | <span class="course-math" data-tex="A_6, A_3, A_1" data-display="false"><code>A_6, A_3, A_1</code></span>           |
| 31  | <span class="course-math" data-tex="11111" data-display="false"><code>11111</code></span>              | <span class="course-math" data-tex="00110011" data-display="false"><code>00110011</code></span>                    | <span class="course-math" data-tex="A_5, A_4, A_1, A_0" data-display="false"><code>A_5, A_4, A_1, A_0</code></span>      |

**Combinational Circuit Implementation（ROM 实现组合逻辑）**
- ROM 既可看作存有固定字的存储器，也可看作“译码器（最小项发生器）+ 或门”的组合逻辑电路，每个输出都是**最小项之和（Sum of Minterms）**，例如：

<span class="course-math course-math-display" data-tex="A_7(I_4, I_3, I_2, I_1, I_0) = \sum(0, 2, 3, \dots, 29)" data-display="true"><code>A_7(I_4, I_3, I_2, I_1, I_0) = \sum(0, 2, 3, \dots, 29)</code></span>
- **一般规模**：<span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 输入、<span class="course-math" data-tex="m" data-display="false"><code>m</code></span> 输出组合电路需 <span class="course-math" data-tex="2^n \times m" data-display="false"><code>2^n \times m</code></span> ROM。
- **三步设计法**：① 确定 ROM 规模 <span class="course-math" data-tex="\to" data-display="false"><code>\to</code></span> ② 写出编程真值表 <span class="course-math" data-tex="\to" data-display="false"><code>\to</code></span> ③ 真值表直接对应熔丝图（**无需卡诺图化简**）。

例如，用 ROM 实现一个求平方的电路：输入 3 位数 <span class="course-math" data-tex="A_2A_1A_0" data-display="false"><code>A_2A_1A_0</code></span>，输出它的平方 <span class="course-math" data-tex="B_5B_4B_3B_2B_1B_0" data-display="false"><code>B_5B_4B_3B_2B_1B_0</code></span>（最大 <span class="course-math" data-tex="7^2=49" data-display="false"><code>7^2=49</code></span>，需要 6 位）。
直接做需要 <span class="course-math" data-tex="2^3\times6" data-display="false"><code>2^3\times6</code></span> 的 ROM。但从真值表可以看出 <span class="course-math" data-tex="B_0=A_0" data-display="false"><code>B_0=A_0</code></span>，<span class="course-math" data-tex="B_1=0" data-display="false"><code>B_1=0</code></span>，这两位不用存，所以只需要 <span class="course-math" data-tex="8\times4" data-display="false"><code>8\times4</code></span> ROM：
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-11.webp' | relative_url }}{% raw %}" alt="Memory - 内存-11" width="560" height="217" loading="lazy" decoding="async">


### Programmable Logic Array（PLA）
{: #section-6 }


- **可编程与阵列（生成任意乘积项）+ 可编程或阵列（生成乘积项之和）**。
- **相比 PROM 的优势**：
  1. **更灵活**：PLA 支持任意“与-或（SOP）”乘积项组合，而 PROM 只能用最小项之和；
  2. **电路更省**：PLA 只生成所需乘积项（且可跨输出共享），而 PROM 必须生成全部 <span class="course-math" data-tex="2^n" data-display="false"><code>2^n</code></span> 个最小项

例如：<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-9.webp' | relative_url }}{% raw %}" alt="Memory - 内存-9" width="573" height="399" loading="lazy" decoding="async">
*PLA Programming Table*

|                  |     | Inputs  |         |         | Outputs              |                      |
| :--------------- | :-- | :------ | :------ | :------ | :------------------- | :------------------- |
| **Product Term** |     | **<span class="course-math" data-tex="A" data-display="false"><code>A</code></span>** | **<span class="course-math" data-tex="B" data-display="false"><code>B</code></span>** | **<span class="course-math" data-tex="C" data-display="false"><code>C</code></span>** | **(T)**<br>**<span class="course-math" data-tex="F_1" data-display="false"><code>F_1</code></span>** | **(C)**<br>**<span class="course-math" data-tex="F_2" data-display="false"><code>F_2</code></span>** |
| <span class="course-math" data-tex="AB&#x27;" data-display="false"><code>AB&#x27;</code></span>            | 1   | 1       | 0       | —       | 1                    | —                    |
| <span class="course-math" data-tex="AC" data-display="false"><code>AC</code></span>             | 2   | 1       | —       | 1       | 1                    | 1                    |
| <span class="course-math" data-tex="BC" data-display="false"><code>BC</code></span>             | 3   | —       | 1       | 1       | —                    | 1                    |
| <span class="course-math" data-tex="A&#x27;BC&#x27;" data-display="false"><code>A&#x27;BC&#x27;</code></span>          | 4   | 0       | 1       | 0       | 1                    | —                    |

这里 `1` 接通、`—` 断开（或门悬空输入等效为 `0`）；表头 **`(T)`** 表示 XOR 接 `0`（原码），**`(C)`** 表示 XOR 接 `1`（取反）。

- **例题**：用 PLA 实现

<span class="course-math course-math-display" data-tex="F_1(A,B,C) = \sum(0,1,2,4), \qquad F_2(A,B,C) = \sum(0,5,6,7)" data-display="true"><code>F_1(A,B,C) = \sum(0,1,2,4), \qquad F_2(A,B,C) = \sum(0,5,6,7)</code></span>

- **核心思路**：PLA 的优化目标是**使不同乘积项的总数最少**，因此必须同时对每个函数的**原函数（圈 1）和反函数（圈 0）** 做卡诺图化简，再选公共乘积项最多的组合！
  - <span class="course-math" data-tex="F_1" data-display="false"><code>F_1</code></span> 圈 1：<span class="course-math" data-tex="F_1 = A&#x27;B&#x27; + A&#x27;C&#x27; + B&#x27;C&#x27;" data-display="false"><code>F_1 = A&#x27;B&#x27; + A&#x27;C&#x27; + B&#x27;C&#x27;</code></span>（3 项）；
  - <span class="course-math" data-tex="F_1" data-display="false"><code>F_1</code></span> 圈 0（<span class="course-math" data-tex="m_3,m_5,m_6,m_7" data-display="false"><code>m_3,m_5,m_6,m_7</code></span>）：<span class="course-math" data-tex="F_1&#x27; = \mathbf{AB} + \mathbf{AC} + BC \implies F_1 = (\mathbf{AB} + \mathbf{AC} + BC)&#x27;" data-display="false"><code>F_1&#x27; = \mathbf{AB} + \mathbf{AC} + BC \implies F_1 = (\mathbf{AB} + \mathbf{AC} + BC)&#x27;</code></span>（3 项，取 `(C)`）；
  - <span class="course-math" data-tex="F_2" data-display="false"><code>F_2</code></span> 圈 1：<span class="course-math" data-tex="F_2 = \mathbf{AB} + \mathbf{AC} + A&#x27;B&#x27;C&#x27;" data-display="false"><code>F_2 = \mathbf{AB} + \mathbf{AC} + A&#x27;B&#x27;C&#x27;</code></span>（3 项，取 `(T)`）；
  - <span class="course-math" data-tex="F_2" data-display="false"><code>F_2</code></span> 圈 0（<span class="course-math" data-tex="m_1,m_2,m_3,m_4" data-display="false"><code>m_1,m_2,m_3,m_4</code></span>）：<span class="course-math" data-tex="F_2&#x27; = A&#x27;C + A&#x27;B + AB&#x27;C&#x27;" data-display="false"><code>F_2&#x27; = A&#x27;C + A&#x27;B + AB&#x27;C&#x27;</code></span>（3 项）。
- **最优组合**：选 <span class="course-math" data-tex="(F_1&#x27;, F_2)" data-display="false"><code>(F_1&#x27;, F_2)</code></span>，共享 **<span class="course-math" data-tex="AB" data-display="false"><code>AB</code></span>** 和 **<span class="course-math" data-tex="AC" data-display="false"><code>AC</code></span>** 两项，总共只需 **4 个不同乘积项**（若都用原函数则需 6 项）：

|   (参考)   | Product Term | <span class="course-math" data-tex="A" data-display="false"><code>A</code></span> | <span class="course-math" data-tex="B" data-display="false"><code>B</code></span> | <span class="course-math" data-tex="C" data-display="false"><code>C</code></span> | <span class="course-math" data-tex="F_1" data-display="false"><code>F_1</code></span> (C) | <span class="course-math" data-tex="F_2" data-display="false"><code>F_2</code></span> (T) |
| :------: | :----------: | :-: | :-: | :-: | :-------: | :-------: |
|   <span class="course-math" data-tex="AB" data-display="false"><code>AB</code></span>   |      1       |  1  |  1  |  -  |     1     |     1     |
|   <span class="course-math" data-tex="AC" data-display="false"><code>AC</code></span>   |      2       |  1  |  -  |  1  |     1     |     1     |
|   <span class="course-math" data-tex="BC" data-display="false"><code>BC</code></span>   |      3       |  -  |  1  |  1  |     1     |     -     |
| <span class="course-math" data-tex="A&#x27;B&#x27;C&#x27;" data-display="false"><code>A&#x27;B&#x27;C&#x27;</code></span> |      4       |  0  |  0  |  0  |     -     |     1     |


## 时序可编程器件（FPGA）
{: #section-7 }


FPGA (Field Programmable Gate Array)
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-10.webp' | relative_url }}{% raw %}" alt="Memory - 内存-10" width="643" height="312" loading="lazy" decoding="async">
**Simple FPGA Logic Cell（FPGA 逻辑单元内部结构）**
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-12.webp' | relative_url }}{% raw %}" alt="Memory - 内存-12" width="420" height="346" loading="lazy" decoding="async">
1. **组合逻辑——查找表（LUT, Look-Up Table）**：本质是一个小型 SRAM，存放真值表，可实现任意 <span class="course-math" data-tex="n" data-display="false"><code>n</code></span> 输入组合布尔函数（图中为 6 输入 LUT）。
2. **算术逻辑——专用进位链（Carry Chain）**：提供 `Carry In` <span class="course-math" data-tex="\to" data-display="false"><code>\to</code></span> `Carry Out` 高速通道，专门加速加法、计数等算术运算。
3. **寄存器（Register）**：可实现锁存器或 D/JK/SR/T 等触发器功能（带时钟与 `S/R` 置位/复位）；且 LUT 输出既可送入触发器 `D` 端形成时序逻辑，也可直接旁路输出形成纯组合逻辑。

**Simple FPGA Routing Cell（布线单元）**
<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-13.webp' | relative_url }}{% raw %}" alt="Memory - 内存-13" width="552" height="305" loading="lazy" decoding="async">
- **输入**：用 MUX 选择把哪根线接到逻辑块（CLB）的输入。
- **输出**：用三态缓冲器（Tristate Buffer）选择把输出送到哪根线上。
- 各段线路之间再由布线开关（Routing Switch）连接，这样就能把多个 CLB 和 I/O 连成完整的电路。

**例子：用 FPGA 实现 JK 触发器**
JKFF 的特征方程为 <span class="course-math" data-tex="Q(t+1)=JQ(t)&#x27;+K&#x27;Q(t)" data-display="false"><code>Q(t+1)=JQ(t)&#x27;+K&#x27;Q(t)</code></span>，是 <span class="course-math" data-tex="J,K,Q(t)" data-display="false"><code>J,K,Q(t)</code></span> 的 3 输入函数，因此：
- 用一个 3 输入 LUT（LUT3）存下它的真值表，算出次态；
- LUT 的输出接到 D 触发器（图中的 FDRE）的 `D` 端，<span class="course-math" data-tex="Q" data-display="false"><code>Q</code></span> 再反馈回 LUT 的输入；
- <span class="course-math" data-tex="Q&#x27;" data-display="false"><code>Q&#x27;</code></span> 由另一个 1 输入 LUT（LUT1）取反得到。

<img class="course-image" src="{% endraw %}{{ '/assets/courses/%E7%AC%94%E8%AE%B0%E4%BE%9D%E8%B5%96/%E5%9B%BE%E7%89%87/Memory%20-%20%E5%86%85%E5%AD%98-14.webp' | relative_url }}{% raw %}" alt="Memory - 内存-14" width="600" height="190" loading="lazy" decoding="async">
{% endraw %}
