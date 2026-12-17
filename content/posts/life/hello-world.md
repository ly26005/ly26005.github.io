---
title: "Hello Wings Blog：从这里开始记录"
date: 2026-12-17T11:00:00+08:00
draft: false
categories: ["生活"]
tags: ["随笔", "建站"]
summary: "Wings Blog 的第一篇文章，记录建站初衷、六个写作方向，以及全站排版与多媒体能力演示。"
aliases: ["/posts/hello-world/"]
---

## 为什么叫 Wings Blog

一直想有一个干净、安静、完全属于自己的角落，把平时读到的好文字、工程实践里踩过的坑、还有对生活的零星感受留下来。于是有了 **Wings Blog**。

## 这里会写些什么

博客的文章主要围绕六个方向展开，后续可以在首页或顶部「分类」中按主题快速筛选：

- **通信**：无线通信基础、信号处理、协议与系统思考。
- **芯片**：体系架构、数字/模拟设计、工艺与 EDA 笔记。
- **AI**：机器学习、大模型原理与工程实践。
- **历史**：历史事件梳理、人物脉络与读史随笔。
- **生活**：日常随想、效率工具、旅行与观察。
- **文学**：读书摘录、书评以及偶尔的文字创作。

## 能力测试：全功能演示

下面集中测试博客的常用排版、图表、音视频与交互功能，后续写长文时可以直接作为参考模板。

### 1. 数学公式（KaTeX）

在加性高斯白噪声信道下，香农信道容量公式[^1]可以写作 $C = B \log_2(1 + \text{SNR})$，展开为比特率形式：

$$
C = B \log_2\left(1 + \frac{P}{N_0 B}\right)
$$

### 2. 代码块与一键复制

```bash
hugo new content/posts/ai/my-next-post.md
hugo server -D
```

### 3. Mermaid 架构流程图

支持直接用 Markdown 代码块绘制通信链路、芯片框图或推理流程：

```mermaid
flowchart LR
    A["信源编码"] --> B["信道编码"]
    B --> C["数字调制"]
    C --> D["AWGN 信道"]
    D --> E["解调译码"]
```

### 4. Excalidraw 手绘架构图（SVG 矢量）

Excalidraw 画完后导出为 `.svg` 放进 `static/images/`（或单篇文章目录），网页端即可无损高清渲染，并支持点击灯箱放大：

{{< figure src="/images/wings-pipeline.excalidraw.svg" align="center" caption="图 1：Wings Blog 发布流程（Excalidraw 导出 SVG，点击可放大预览）" >}}

### 5. 带图注插图与灯箱放大

{{< figure src="/images/wings-illustration.jpg" align="center" caption="图 2：Wings Blog 暖纸极简插画（点击图片可放大预览）" >}}

### 6. 本地视频与音频

调制信号包络波形演示视频（存放于 `static/videos/`）：

{{< video src="/videos/signal-demo.mp4" >}}

音频播放测试（存放于 `static/audio/`）：

{{< audio src="/audio/chime-demo.m4a" >}}

### 7. 引用块与 Callout 提示框

普通引用块（文学摘录 / 历史原文）：

> 凡是过往，皆为序章。写作的意义，往往在于把转瞬即逝的思绪锚定成可回溯的坐标。

高亮提示卡片：

> [!TIP] 写作习惯小贴士
> 新建文章时使用 `hugo new content/posts/xxx.md`，即可自动生成包含分类、标签和摘要的标准模板。

> [!NOTE] 图片与媒体存放规范
> 本地图片放到 `static/images/`，视频放到 `static/videos/`，音频放到 `static/audio/`，正文直接以 `/images/...`、`/videos/...` 引用。

### 8. 折叠面板

{{< collapse summary="点击展开：香农极限与带宽效率简记" >}}
当频谱效率 $\eta = C / B \to 0$ 时，实现可靠通信所需的最小每比特信噪比为著名的香农极限：

$$
\left(\frac{E_b}{N_0}\right)_{\min} = \ln 2 \approx -1.59\text{ dB}
$$
{{< /collapse >}}

### 9. 表格与待办清单

| 分类 | 核心关注点 | 常见内容形式 |
| :--- | :--- | :--- |
| 通信 | 物理层、MIMO、协议栈 | 公式推导 + Mermaid 框图 |
| 芯片 | 架构、RTL、工艺与 EDA | 波形图 + 表格对比 |
| AI | 原理剖析、实验记录 | 代码块 + 评测数据 |
| 历史 / 文学 / 生活 | 读史笔记、书评与随想 | 引用块 + 图文长文 |

建站收尾清单：

- [x] 搭建 Hugo + PaperMod 与暖纸主题样式
- [x] 配置 6 大分类筛选器、公式、Mermaid 与灯箱
- [x] 验证插图、视频、音频、表格与折叠面板渲染
- [ ] 发布第一篇通信或芯片专题笔记

欢迎来到 Wings Blog，第一篇先写到这里，下一篇见。

[^1]: Claude E. Shannon, *A Mathematical Theory of Communication*, Bell System Technical Journal, 1948.
