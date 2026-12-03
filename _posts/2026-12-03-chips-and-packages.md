---
layout: post
title: "The Rabbit Hole that is Chip Packaging — 芯片封装这只兔子洞"
date: 2026-12-03 09:00:00 +0800
categories: [半导体技术]
tags: [先进封装, CoWoS-L, 2.5D封装, 3D封装, HBM, Blackwell Ultra, TSV, Chiplet]
description: "转载 Gaurav Jain 的芯片封装入门：从晶圆、裸片、倒装 BGA 与扇出，讲到硅中介层、CoWoS-L、Blackwell Ultra、HBM 与 3D 堆叠；附完整英文原文、10 张本地化配图及中文深度解读。"
toc: true
---

> 本文整理自 **Gaurav Jain / Gaurav's corner**，原文发表于 **2026-11-27**：[*The Rabbit Hole that is Chip Packaging*](https://gauravjain.bearblog.dev/chips-and-packages/)。
>
> 结构为 **英文原文完整转载 + 中文深度解读**。原文为公开文章，文中 10 张正文图片已按原位置本地化；仅调整排版、图片路径和内部图号链接，著作权归原作者及各图片来源所有。
>
> 口径提示：原文是一篇高质量入门导览，不是同行评审论文。NVIDIA 的 10 TB/s NV-HBI 可由其官方资料交叉核对；d-Matrix 的带宽与能效数字属于厂商自述，本文解读部分将单独标注证据等级。

---

# 第一部分：英文原文（Original Article）

## The Rabbit Hole that is Chip Packaging

![Screenshot from 2026-11-27 10-03-19](/assets/img/posts/chips-and-packages/fig00-llm-inference-hardware-bottlenecks.webp)

*Source: [Ma and Patterson, 2026](https://arxiv.org/pdf/2601.05047), Figure 2.*

Came across this recent figure from [Challenges and Research Directions for Large Language Model Inference Hardware](https://arxiv.org/pdf/2601.05047) by Xiaoyu Ma and David Patterson and I realized how little I know about the entire chip packaging stack. I have heard these for years and worked with folks who are experts in these domains, but most of my understanding came from by being in those rooms.

The paper is a quick read but the TLDR is that LLM inference is bounded by memory and interconnect bandwidth and not compute. So more forward looking architectures should continue to focus on the former.

Now, going back to the rabbit hole that is chips, dies, and packaging. Here's a distilled version of my time spent learning about these from the digital machine gods. This is a high-level overview of the different chip components that come together to deliver the machine intelligence we have all been burning through. I will go from a die, to a package, to 2.5D and 3D packages.

## Dies, Packages, and where the memory goes

![die2](/assets/img/posts/chips-and-packages/fig01-wafer-to-packaged-chip.webp)

*Figure 1. From wafer to packaged chip.*
{: #figure-1 }

Wafer - a thin, circular disc of silicon on which many integrated circuits are fabricated is the starting point for everything. Each wafer is sliced into numerous dies (as seen in [Figure 1](#figure-1)). The die is the heart of everything. It's one bare piece of silicon with circuits on it. (Cerebras here is the famous exception as it uses nearly the entire wafer for one chip.)

However, a die alone though is not sufficient. It is when one or more dies that go into a package, which provides the mechanical protection, thermal management, and electrical connectivity, is when the die is of any use. The dies are mounted onto the package substrate, either directly or through a silicon interposer (more below).

The rest of the blog is about how dies are connected to the outside world (circuit board) and to each other.

### Package

A package provides one or more dies electrical connectivity to the circuit board, mechanical protection, and thermal management.

![package](/assets/img/posts/chips-and-packages/fig02-flip-chip-bga-package.webp)

*Figure 2. Side view of one die in a flip-chip BGA package.*
{: #figure-2 }

[Figure 2](#figure-2) shows a side view of one die in a flip-chip BGA package. The silicon die (can be anything but assume a compute die) is connected to the circuit board through a package substrate. This substrate provides electrical routing and mechanical support. The bumps from the die and the solder balls from the package substrate don't map one to one. Essentially, many belong to the same electrical network and thus, merge inside the substrate.

![2p5d](/assets/img/posts/chips-and-packages/fig02a-fan-out-illustration.webp)

Another thing to keep in mind is the **Fan-Out**. The bumps under the die are packed tightly but if you notice in [Figure 2](#figure-2), the solder balls are spaced further apart. This redistribution of electrical connections from the finer pitch bumps to a coarser pitch is called fan-out. One of the reasons for this is circuit boards cannot accommodate the fine interconnect pitch of the silicon die. If you are wondering what a **pitch** means in the first place, then [Figure 3](#figure-3) shows exactly that.

Pitch is the distance from center of one bump to the center of the next. A smaller pitch means more bumps fit under the same die - thus more electrical connections. These bump connections are also used in die-to-die connection, through wiring in the layer beneath the dies, as seen in [Figure 4](#figure-4).

![pitch](/assets/img/posts/chips-and-packages/fig03-bump-pitch.webp)

*Figure 3. Pitch is the center-to-center distance between neighbouring bumps.*
{: #figure-3 }

### 2.5D Package

This is perhaps the most commonly talked about package in recent times. This was pioneered in production by Xilinx in one of their Virtex FPGAs but has since then been heavily used by the industry.

![image](/assets/img/posts/chips-and-packages/fig04-2-5d-package-top.webp)

*Figure 4. A 2.5D package from above: dies sit side by side on a shared interposer.*
{: #figure-4 }

A more recent example of this is the Blackwell Ultra GPU ([Figure 5](#figure-5)) on the Grace Blackwell Superchip which has each GPU comprised of two dies and eight HBM stacks packaged using the [TSMC CoWoS-L technology](https://www.tomshardware.com/tech-industry/nvidia-shifts-to-cowos-l-packaging-for-blackwell-gpu-production-ramp-up). CoWoS-L combines the redistribution layers with small embedded silicon bridges (called Local Silicon Interconnects) instead of using a large monolithic silicon interposer used in CoWoS-S.

![blackwell-gpu-ultra](/assets/img/posts/chips-and-packages/fig05-blackwell-ultra-floorplan.webp)

*Figure 5. Floorplan of the Blackwell Ultra GPU: two dies joined by NV-HBI. Source: [NVIDIA Developer Blog](https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era).*
{: #figure-5 }

Here's GPT Astra's representation of the CoWoS-L packaging for the Blackwell Ultra GPU ([Figure 6](#figure-6)). As it shows, the two GPU dies are connected to each other using the NV-HBI, a 10 TB/s die-to-die link. This and the interface between the GPU die and HBM are a part of the CoWoS-L interposer (RDL + embedded silicon bridges).

![blackwell-cowos](/assets/img/posts/chips-and-packages/fig06-blackwell-cowos-l.svg)

*Figure 6. Schematic cross-section of the Blackwell Ultra GPU package on CoWoS-L. Drawn by GPT Astra, not to scale.*
{: #figure-6 }

I digress. And I believe I haven't yet introduced what is a Silicon interposer. As you'd have guessed, it's nothing but a medium that provides high-density electrical routing between the dies mounted on it, such as a compute die and its corresponding HBM stacks. The silicon interposer is needed because these dies exchange a huge amount of data and need thousands of wires between them. Unlike the package substrate, the interposer is made with chip-fabrication processes and is able to achieve about 20x finer wires.

![top-bottom-2p5d-package](/assets/img/posts/chips-and-packages/fig07-2-5d-package-side.webp)

*Figure 7. The same 2.5D package from the side.*
{: #figure-7 }

A thing to note in [Figure 7](#figure-7) is the orange wires show the data path between the compute die and the memory - that never leaves the interposer. Power and ground are shown in red - they come up from the circuit board through the package substrate and reach the dies through through-silicon-vias (TSVs). TSVs are copper connections that pass through the silicon of the interposer. This vertical route is also used by the signals that need to leave the package.

### 3D package

This is the one the world is raving about most in recent times. A 3D package stacks dies on top of each other and connects them vertically. HBMs are the cleanest example of this kind of packaging ([Figure 8](#figure-8), left) as they are comprised of vertically stacked DRAM dies, connected to the base die through TSVs. This packaging using TSVs allows dense, high-speed vertical pathways and greater capacity within a compact footprint.

![3D](/assets/img/posts/chips-and-packages/fig08-3d-stacking.webp)

*Figure 8. Two ways to stack dies: an HBM stack (left) and a compute die on a DRAM die (right).*
{: #figure-8 }

The compute world has now been heads-down focused on making 3D packaging work with compute dies stacked on top of DRAM dies ([Figure 8](#figure-8), right). [d-Matrix Raptor](https://www.d-matrix.ai/going-vertical-why-we-created-a-3d-dram-solution-to-advance-low-latency-ai-inference/) is one such instance which allows them to achieve 10x bandwidth of HBM4 at almost 1/10th the power consumption per bit.

In addition to the engineering complexity, one of the biggest challenges for such 3D configurations is the heat management. The compute die is placed on top of the memory and the two dies are connected by microbumps. Heat is much harder to remove from such a stack and thus, the commercial viability of this still remains to be seen.

## Final note and Glossary

Semiconductors, package, chips, dies, etc. are such an extensive topic and this post doesn't even scratch the surface. My intention here was to capture some things I have been reading about to understand more about the industry, more so since I have been a part of the same for some time. There are some additional topics that I am inclined to dive into - [Locality Domains on Blackwell GPUs](https://arxiv.org/pdf/2611.07535) and [Scaling of 3D DRAM solutions for AI inference](https://www.d-matrix.ai/going-vertical-why-we-created-a-3d-dram-solution-to-advance-low-latency-ai-inference/) - hopefully in due time.

### Quick Glossary -

| Term | Meaning |
|---|---|
| Wafer | Round disc of silicon on which many dies are built at once. |
| Die | One piece of silicon with an integrated circuit, cut from a wafer. |
| Package | The assembly around one or more dies that connects, protects and cools them. |
| PCB | Printed circuit board: the board a package is soldered to. |
| Flip-chip | Mounting a die with its active surface facing down, on bumps. |
| BGA | Ball grid array: a package whose connections are a grid of solder balls underneath. |
| Bump | Small metal joint between a die and the surface below it. |
| C4 bump | The standard flip-chip solder bump, about 150 µm apart in the example here. |
| Microbump | A much smaller bump, about 40 to 55 µm apart, used on interposers and inside die stacks. |
| Solder ball | Larger joint between a package and the PCB, about 1 mm apart. |
| Pitch | Centre-to-centre distance between neighbouring bumps. |
| Fan-out | Spreading connections from a fine pitch to a coarser one. Also a family of packaging technologies that uses redistribution layers to extend connections beyond the die footprint. |
| Package substrate | Multilayer wiring board that forms the base of a package. |
| Via | A vertical connection between wiring layers. |
| TSV | Through-silicon via: a vertical copper connection through the silicon of a die or interposer. |
| Interposer | A high-density wiring layer between the dies and the package substrate. |
| TIM | Thermal interface material: transfers heat from the die to the lid. |
| Underfill | Epoxy-based material that fills the gap around the bumps. |
| DRAM | Dynamic RAM: the dense memory used for main memory and in HBM. |
| SRAM | Static RAM: faster than DRAM, with a much larger cell. Embedded SRAM is fabricated in the same CMOS process as the logic around it. |
| HBM | High-bandwidth memory: a stack of DRAM dies on a base die, joined by TSVs. |
| 2D | Conventional packaging: dies mounted directly onto the package substrate. |
| 2.5D | Dies side by side, connected through a shared high-density layer such as an interposer. |
| 3D | Dies stacked on top of each other and connected vertically. |

---

# 第二部分：中文深度解读

## 一句话定位：封装不是芯片的外壳，而是带宽、功耗和散热的物理实现

这篇文章最有价值的地方，不是又列了一遍 CoWoS、TSV、HBM 等名词，而是把它们放回同一条实体链路：**晶圆上的电路必须通过逐级变粗的互连，最终接到主板；多颗裸片又必须通过逐级变细、变短的互连，尽量像一颗芯片那样交换数据。**

这两股方向相反的需求，正是先进封装的核心矛盾：

- 向外连接时，要把裸片底部的细间距凸点转换成主板可制造、可焊接、可维修的粗间距焊球；
- 向内连接时，要让计算裸片、I/O 裸片和 HBM 之间拥有尽可能多、尽可能短的并行通道；
- 同时还要把数百瓦到上千瓦的热量导出去，并让结构在热循环中不翘曲、不开裂。

因此，封装并不是计算完成后的“包装步骤”。对于 AI 加速器，它已经进入体系结构本身：内存放在哪里、裸片如何拆分、die-to-die 链路多宽、功率从哪里进入、热从哪里排出，都会反过来决定模型能跑多快。

## 先把层级看清：每一层都在做一次尺度转换

| 层级 | 主要对象 | 典型连接尺度 | 核心任务 | 主要约束 |
|---|---|---|---|---|
| 晶圆 | 大量待切割裸片 | 芯片制造尺度 | 批量制造晶体管与金属互连 | 缺陷密度、光刻尺寸、良率 |
| 裸片（die） | 计算、I/O、SRAM/DRAM 等功能块 | 片上纳米至微米级金属层 | 完成逻辑和存储 | 面积、功耗密度、reticle 上限 |
| 凸点 / 混合键合 | die 与下层载体、die 与 die | 数十至数百微米；混合键合可更细 | 建立垂直电气连接 | pitch、接合良率、热机械应力 |
| 中介层 / RDL / 硅桥 | 计算 die 与 HBM、chiplet 之间 | 高密度封装布线 | 提供短距离、高并行度互连 | 布线密度、尺寸、成本、翘曲 |
| 封装基板 | 封装内部到 BGA | 较粗的多层有机布线 | 扇出、供电、机械支撑 | 层数、过孔、材料、尺寸与良率 |
| BGA 与 PCB | 封装到系统主板 | 约毫米级焊球与板级走线 | 接入电源、网络和系统 I/O | 可制造性、信号完整性、维修性 |

原文对 fan-out 的解释尤其关键。这里的“扇出”首先是一个几何动作：把高密度的 die bump 映射到更稀疏的 BGA。要注意，它同时也是一类封装技术的名称，因此不能把“发生了连接扇出”与“使用 Fan-Out Wafer-Level Packaging”简单画等号。

Pitch 则是整篇文章最重要、却最容易被当作术语略过的变量。若连接点近似排成二维阵列，pitch 缩小一半，单位面积可容纳的连接数量在理想情况下可接近四倍。更多连接意味着可以用更多低速并行通道换取总带宽，也能缩短走线、降低单 bit 能耗；代价是制造、对准、底部填充、检测和可靠性都变难。

## 2D、2.5D、3D：名称说的是拓扑，不直接代表先进程度

原文的分类是一个很好的入口，但需要补上三个容易混淆的边界。

**第一，2.5D 的关键不是“看起来平铺”，而是 active die 之间隔着一层高密度的被动互连。** 计算 die 与 HBM 并排放置，通过硅中介层、RDL interposer 或局部硅桥通信。它们没有直接上下堆叠，因此称为 2.5D；但 HBM 堆栈内部本身又是 DRAM die 的 3D 堆叠。

**第二，一个产品可以同时包含 2.5D 与 3D。** “GPU + 多堆 HBM”在封装总体上通常是 2.5D；每一堆 HBM 内部是 3D；如果 GPU 内部再用混合键合叠加 cache 或计算 chiplet，产品便同时跨越多种集成层级。用单个标签描述整颗复杂封装，往往会丢掉最重要的信息。

**第三，3D 不等于一律更快。** 垂直连接更短、I/O 密度更高，理论上能降低能耗并提升带宽，但热源、供电、测试和良率也被叠在一起。一个上层逻辑 die 的坏点可能让下层昂贵存储一并报废；越晚才发现缺陷，损失的已知良品价值越高。因此 3D 的竞争力取决于 bonding、known-good-die 测试、热路径和系统软件是否共同成熟，而不是只看互连 pitch。

## Blackwell Ultra 案例：CoWoS-L 到底解决了什么

原文用 Blackwell Ultra 把抽象层级落到一颗真实 GPU。这里可以把数据路径分成三类：

1. **GPU die ↔ GPU die**：两颗 reticle 级 die 由 NV-HBI 连接。NVIDIA 官方公开口径为 10 TB/s，使两个物理 die 在 CUDA 编程模型中表现为一个加速器。
2. **GPU die ↔ HBM**：需要极宽的并行接口和极短走线，主要在高密度 interposer/RDL 层完成，而不是绕到 PCB。
3. **封装 ↔ 主板**：电源、地、PCIe、NVLink 等系统级连接再经封装基板和 BGA 进入 PCB。

CoWoS-L 的意义，不是简单地“去掉硅中介层”。它保留 RDL interposer，并只在需要最高布线密度的位置嵌入小型 Local Silicon Interconnect。相较 CoWoS-S 的大面积硅中介层，这种设计试图把昂贵的硅布线资源集中在 die-to-die 接缝附近，同时用 RDL 承担更大范围的布线。

原文说硅中介层可实现“约 20 倍更细的线”，适合作为数量级直觉，但不宜当成普适常数。结果取决于比较的是哪一代有机基板、RDL 线宽/线距、硅后段工艺和可靠性规则。真正稳定的结论是：**芯片工艺制造的被动硅布线通常比有机基板更密，但也更贵、更受面积与制造流程约束。**

## 为什么 LLM 推理把封装推到前台

原文从 Ma 与 Patterson 的推理硬件图出发，这个起点非常准确。低 batch decode 经常受权重与 KV cache 搬运限制；MoE 又把部分数据搬运从 HBM 延伸到 die-to-die、GPU-to-GPU 乃至 rack fabric。于是系统性能不再只由乘法器数量决定，而受一条更长的数据路径约束：

`DRAM cell → HBM TSV → base die → interposer/RDL → compute die → package I/O → board/network`

这条路径中的任何一级都可能成为瓶颈。封装的贡献可以概括为三点：

- **扩大内存接口宽度**：HBM 通过极宽接口降低达到目标带宽所需的单通道速率；
- **缩短高流量路径**：计算 die 与 HBM 的流量留在封装内，不必穿过长 PCB 通道；
- **扩大单一计算域**：chiplet 与 die-to-die 链路绕过单片 reticle 限制，让更多晶体管在逻辑上组成一个加速器。

但封装不能消灭 memory wall。它只是在给定成本、功率和热预算下，把数据移动的物理边界往外推。模型规模、KV cache、稀疏路由和并发继续增长后，瓶颈还会转移到封装外的 GPU 互联与光网络。

## 3D DRAM：收益很诱人，证据口径必须拆开

原文引用 d-Matrix Raptor，称其可达到 HBM4 的 10 倍带宽、约十分之一每 bit 功耗。这个数字在文章中来自 d-Matrix 自家材料，应该读作**产品架构主张**，而不是独立第三方基准。

比较此类数字时至少要追问四个问题：

| 问题 | 为什么重要 |
|---|---|
| 比较的是封装内部总带宽、可持续应用带宽，还是单 die 接口带宽？ | 三者可能相差很大，不能直接互换 |
| 每 bit 能耗统计到哪里？ | 只算垂直 I/O、算 PHY，还是包括 DRAM 阵列、时钟、控制器与数据搬运？ |
| 容量是否相当？ | 超高带宽的近存储层若容量更小，不能直接替代大容量 HBM |
| 工作负载和数据复用是否一致？ | 推理中的 token、batch、模型结构会改变带宽利用率 |

另一方面，原文把“3D 商业可行性仍待观察”限定在 compute-on-DRAM 场景才更准确。3D NAND、HBM、AMD 3D V-Cache 和多种 logic-on-logic 产品已经证明 3D 集成能够商业化；真正尚未充分验证的是：**把高功耗计算层直接叠到大容量 DRAM 上之后，能否同时获得良率、散热、容量、带宽和成本优势。**

## 热不是附属问题，而是 3D 的上限函数

电连接缩短时，热路径未必同步缩短。将计算 die 叠在 DRAM 上方可能带来三重冲突：

- 计算层希望靠近散热盖，存储层却被压在热源下方；
- DRAM 对温度敏感，温度升高会增加刷新需求并影响保持时间；
- 更细的垂直连接和更薄的 die 提升密度，却让热应力、翘曲和机械可靠性更难控制。

因此，评价 3D 架构不能只看 TB/s 和 pJ/bit，还要同时看温度分布、热点、峰值功耗、持续频率、冷却方案以及热循环后的互连寿命。很多漂亮的带宽数字来自短路径的局部物理优势，系统能否长期运行才决定商业价值。

## 可采信度分层

| 结论 | 证据等级 | 判断 |
|---|---|---|
| wafer、die、package、BGA、pitch、TSV、interposer 的基本定义 | 强 | 行业通用概念，原文解释清晰，适合作为入门框架 |
| Blackwell Ultra 由双 die 构成，NV-HBI 为 10 TB/s | 强 | 可由 NVIDIA Developer Blog 的公开规格直接核对 |
| CoWoS-L 以 RDL 加局部硅互连替代大面积单片硅中介层 | 强 | 与 CoWoS-L 的公开结构相符，但具体层数和布线分配依产品而异 |
| 硅中介层线路“约细 20 倍” | 中 | 适合数量级直觉；缺少明确的线宽/线距比较基准，不应外推为固定倍数 |
| d-Matrix Raptor 达到 HBM4 10 倍带宽、约 1/10 每 bit 功耗 | 弱至中 | 厂商自述，需统一容量、统计边界、工作负载和实测条件后才能横向比较 |
| compute-on-DRAM 的商业可行性仍待观察 | 中 | 对该特定形态成立；若泛化到所有 3D 封装则过宽 |

## 原文没有展开、但决定量产成败的六件事

1. **Known-good-die 与测试覆盖率**：如何在堆叠前发现潜在缺陷，避免昂贵好 die 被坏 die 连带报废。
2. **封装良率的乘法效应**：die、interposer、HBM、键合与基板每一级良率都会累积，超大封装尤其敏感。
3. **翘曲与材料热膨胀系数**：硅、有机基板、铜和模封材料在热循环中的伸缩不同，尺寸越大越难控制。
4. **供电网络**：上千瓦级模块不仅需要信号通道，也需要低阻抗电源与地；TSV、背面供电和去耦布局会限制性能。
5. **可维修性与供应链**：先进封装把更多高价值器件绑成一体，返修难度和产能依赖显著上升。
6. **成本口径**：更高带宽是否真的降低每 Token 成本，要把封装、良率、冷却、电力和系统利用率一起计算。

## 与本站现有内容的连接

- [《先进封装：Intel EMIB vs TSMC CoWoS》](/posts/advanced-packaging-intels-emib-vs/)：继续比较局部硅桥、RDL interposer、成本和制造路径。
- [《先进封装与异构集成完全技术概览》](/posts/a-masterclass-on-advanced-packaging/)：补充 2D、2.5D、3D、TSV、RDL 与基板的系统分类。
- [《AI 瓶颈正移向先进封装》](/posts/the-ai-bottleneck-is-moving-to-advanced/)：从产能、材料与供应链角度解释为什么封装会成为 AI 扩展约束。
- [《一块基板不再通吃》](/posts/one-substrate-no-longer-rules-them-all/)：进一步讨论有机、玻璃与硅基板为何走向应用专用化。

## 一句话结论

**先进封装的本质，是在晶体管尺度与数据中心尺度之间，重新安排数据、功率和热的路径。** 2.5D 用高密度横向互连把计算与 HBM 拉近，3D 用垂直互连继续压缩距离；真正决定谁能量产的，不只是 pitch 和峰值带宽，而是良率、散热、供电、测试与成本能否同时闭环。
