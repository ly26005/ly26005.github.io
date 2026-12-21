---
title: "无线 OFDM 系统 MIMO 检测原理与工程方案"
date: 2026-12-21T09:30:00+08:00
draft: false
categories: ["通信"]
tags: ["MIMO", "OFDM", "接收机", "无线通信", "信号处理"]
summary: "面向通信工程实践，系统梳理无线 OFDM 系统 MIMO 检测的问题本质、ZF / 无偏 MMSE / MMSE-IRC 线性基座、QR-SIC / K-Best 球译码等非线性方案、软比特 LLR 生成、基带硬件求解与典型工程落地。"
---

## 1. MIMO 检测解决什么问题

完成 OFDM 的 FFT 和[信道估计]({{< relref "wireless-ofdm-channel-estimation.md" >}})后，每个子载波 $k$ 上的空间复用接收模型可以写作：

$$
\mathbf{y}[k] = \mathbf{H}[k]\,\mathbf{x}[k] + \mathbf{n}[k]
$$

其中 $\mathbf{x}[k] \in \mathbb{A}^{N_t}$ 是 $N_t$ 条空间流上独立调制的 QAM 符号向量（$\mathbb{A}$ 为星座集合），$\mathbf{H}[k] \in \mathbb{C}^{N_r \times N_t}$ 为等效信道矩阵，$\mathbf{n}[k]$ 则同时包含热噪声与同频邻区有色干扰。**MIMO 检测**的任务，就是在 $N_r$ 根接收天线的叠加观测里剥离层间干扰，并向后端 LDPC / Polar 译码器输出高质量的 **软比特对数似然比（LLR）**。

从数学本质看，这是一个带离散星座约束的整数最小二乘问题：

$$
\hat{\mathbf{x}}_{\text{ML}} = \arg\min_{\mathbf{x} \in \mathbb{A}^{N_t}} \|\mathbf{y} - \mathbf{H}\mathbf{x}\|^2
$$

真正的工程难题在于性能与复杂度的巨大鸿沟：穷举搜索的最大似然（ML）检测可拿满 $N_r$ 阶分集增益，但复杂度是 $O(|\mathbb{A}|^{N_t})$——4×4 MIMO 配 16-QAM 就高达 $65{,}536$ 个候选，8×8 配 64-QAM 更是天文数字 $2.8 \times 10^{14}$；而最简单的线性检测虽然只需多项式复杂度，在信道相关性强（条件数 $\kappa(\mathbf{H})$ 大）时分集增益却骤降到 $N_r - N_t + 1$。

{{< figure src="/images/mimo/01_mimo_detection_landscape.svg" align="center" caption="图 1：OFDM-MIMO 逐子载波检测模型与主流算法的性能-复杂度权衡图" >}}

工程上设计 MIMO 检测器，核心是在三组约束之间做折中：**一是误块率（BLER）性能与芯片面积/功耗**（非线性近 ML 增益虽诱人，但并非所有通道维度和调制阶数都值得投入）；**二是吞吐延迟的确定性**（ASIC / FPGA 流水线最怕随机复杂度的搜索算法）；**三是与前后级模块的协同精度**（信道估计误差、$\mathbf{R}_{nn}$ 准确性及 LLR 标定直接决定译码收益）。

---

## 2. 线性检测基座：ZF、无偏 MMSE 与 MMSE-IRC

尽管学术界提出了大量非线性检测算法，但商用基带里扛起绝大多数流量的基石依然是线性检测族——它们都可以统一写作：

$$
\mathbf{G} = \left(\mathbf{H}^H\mathbf{H} + \lambda\mathbf{I}\right)^{-1}\mathbf{H}^H
$$

当 $\lambda = 0$ 时即为 **迫零（ZF）**，$\lambda = \sigma_n^2$ 时即为 **最小均方误差（MMSE）**。

{{< figure src="/images/mimo/02_linear_mmse_irc_pipeline.svg" align="center" caption="图 2：商用白化 MMSE-IRC 线性检测与无偏 LLR 流水线" >}}

### 2.1 ZF 的噪声增强与 MMSE 的偏差-方差折中

ZF 强行彻底消除层间干扰，输出噪声协方差为 $\sigma_n^2(\mathbf{H}^H\mathbf{H})^{-1}$。一旦信道矩阵接近奇异（最小特征值 $\lambda_{\min} \to 0$），对应层的噪声会被按 $1/\lambda_{\min}$ 急剧放大。MMSE 通过对角加载项 $\sigma_n^2\mathbf{I}$ 把最小特征值托住，在“抑干扰”和“防噪放”之间取得线性均方误差最优：高 SNR 下自动退化为 ZF，低 SNR 下自动退化为匹配滤波（MF）。

### 2.2 高阶 QAM 的必做步骤：无偏 MMSE 缩放（Unbiased Scaling）

直接把 $\hat{\mathbf{x}} = \mathbf{G}_{\text{MMSE}}\mathbf{y}$ 送去切片或算 LLR 是个经典新手坑。因为正则化项引入了幅度收缩偏差：记 $\mu_i = [\mathbf{G}_{\text{MMSE}}\mathbf{H}]_{i,i}$（恒有 $0 < \mu_i < 1$），第 $i$ 层输出实际上是 $\hat{x}_i = \mu_i x_i + v_i$（等功率假设下等效干扰加噪声方差为 $\mu_i(1 - \mu_i)$）。对 QPSK 只看象限影响不大，但对 64 / 256 / 1024-QAM，**整体向原点缩水会导致外圈星座点全部判错**！

因此商用流水线必须执行 **无偏缩放** 并给出精确的后验 SINR：

$$
\tilde{x}_i = \frac{\hat{x}_i}{\mu_i}, \qquad \text{SINR}_i = \frac{\mu_i}{1 - \mu_i}
$$

缩放后，每层即可等价为独立的标量 AWGN 信道直接计算软比特。

### 2.3 抗邻区有色干扰：白化 MMSE-IRC

在多小区满载的 LTE / 5G NR 网络里，主要威胁往往不是白热噪声，而是来自邻近基站/用户的强空间有色干扰。**MMSE-IRC（干扰抑制合并）** 将信道估计阶段获得的干扰加噪声协方差矩阵 $\mathbf{R}_{nn}$ 引入检测权重：

$$
\mathbf{G}_{\text{IRC}} = \left(\mathbf{H}^H\mathbf{R}_{nn}^{-1}\mathbf{H} + \mathbf{I}\right)^{-1}\mathbf{H}^H\mathbf{R}_{nn}^{-1}
$$

硬件实现时一般不直接求 $\mathbf{R}_{nn}^{-1}$，而是先做 Cholesky 分解 $\mathbf{R}_{nn} = \mathbf{L}\mathbf{L}^H$，将 $\mathbf{y}$ 和 $\mathbf{H}$ **白化** 为 $\tilde{\mathbf{y}} = \mathbf{L}^{-1}\mathbf{y}$、$\tilde{\mathbf{H}} = \mathbf{L}^{-1}\mathbf{H}$，随后就能直接复用标准白噪声 MMSE 的求逆核。在小区边缘或强 MU-MIMO 干扰下，MMSE-IRC 相比普通 MMSE 常能带来 **3～8 dB** 的解调增益。

---

## 3. 非线性近最优检测：QR-SIC 与 K-Best 球译码

当 $N_r \approx N_t$（例如手机 4T4R 满秩接收）且信道相关性较高时，线性检测会损失高达 $N_t - 1$ 阶分集增益，此时就需要借助非线性检测逼近 ML 性能。

{{< figure src="/images/mimo/03_qr_sic_vs_kbest_tree.svg" align="center" caption="图 3：排序 QR-SIC 逐层消除与固定复杂度 K-Best 球译码树搜索对比" >}}

### 3.1 排序 QR-SIC 与误差传播

对信道矩阵做 QR 分解 $\mathbf{H} = \mathbf{Q}\mathbf{R}$ 后左乘 $\mathbf{Q}^H$，得到上三角等效系统 $\tilde{\mathbf{y}} = \mathbf{R}\mathbf{x} + \tilde{\mathbf{n}}$。最后一层 $x_{N_t}$ 完全不受其它层干扰，可以最先判决，再把已判符号的干扰从上层减去、逐层回代。理论上 **MMSE-SIC** 可逼近 MIMO 信道容量；但前提是“按有效 SINR 从强到弱排序”且首层判决正确——**一旦低 SNR 下首层判错，硬判决误差会像多米诺骨牌一样污染后续所有层**。

### 3.2 深度优先球译码 vs. 固定复杂度 K-Best

球译码（Sphere Decoding, SD）利用 $\mathbf{R}$ 的上三角结构，只搜索欧氏距离落在球半径 $d$ 以内的格点。传统深度优先（DFS）球译码虽然能给出精确 ML 解，但**搜索节点数随 SNR 和信道条件剧烈波动**，在低 SNR 下会退化到指数复杂度，很难塞进有严格微秒级时钟预算的 ASIC 流水线。

因此商用芯片几乎一边倒地选择 **K-Best 广度优先球译码**：在搜索树的每一层，只保留部分欧氏距离（PED）最小的 $K$ 条候选路径[^1]（典型 $K = 8\sim 16$），复杂度严格固定为 $O(K |\mathbb{A}| N_t)$。$K = 1$ 时它退化为 QR-SIC，$K$ 取 8～16 时在 4×4 MIMO 下通常只距精确 ML 不到 0.5 dB，且天然适合全流水硬件展开。

### 3.3 高性价比巧思：双层精确 QR-ML

- **Rank-2 双层精确 QR-ML**：当流数 $N_t = 2$ 时，完全没必要上复杂的树搜索。经 QR 分解后，欧氏距离拆为 $|\tilde{y}_2 - R_{22}x_2|^2 + |\tilde{y}_1 - R_{12}x_2 - R_{11}x_1|^2$；对第二层 $x_2$ 遍历星座 $\mathbb{A}$ 中的每个候选点时，固定 $x_2$ 后的第一层全局最优解 $x_1^*(x_2) = \text{slice}\!\left(\frac{\tilde{y}_1 - R_{12}x_2}{R_{11}}\right)$ 可以 **直接靠最近邻星座切片求出**（对规则方形 QAM 的 I/Q 两路各自做一次四舍五入与边界限幅 round & clip，耗时仅 $O(1)$，无需遍历 $x_1$）。这样总复杂度从 $O(|\mathbb{A}|^2)$ 锐减到仅 $O(|\mathbb{A}|)$（如 64-QAM 从 4096 次降到 64 次），且数学上等价于精确 2 层 ML。

### 3.4 主流检测算法横向对比

| 算法 | 计算复杂度 | 分集增益 | 时延确定性 | 典型工程定位 |
| :--- | :--- | :--- | :--- | :--- |
| **MF / MRC** | $O(N_t N_r)$ | 1（忽略干扰） | 确定 | 大规模天线极端低 SNR 极限 |
| **ZF** | $O(N_t^2 N_r + N_t^3)$ | $N_r - N_t + 1$ | 确定 | 信道极正交、极简原型验证 |
| **MMSE / MMSE-IRC** | $O(N_t^2 N_r + N_t^3)$ | $N_r - N_t + 1$ | 确定 | 商用基带绝对主力（+3～8 dB IRC） |
| **Sorted MMSE-SIC** | $O(N_t^3)$ | 最高 $N_r$（无错传时） | 确定 | 需配合排序或码字级 CRC 抑错传 |
| **2-Layer QR-ML** | $O(\|\mathbb{A}\|)$ | $N_r$（精确 ML） | 确定 | 终端 Rank-2 高性价比标配 |
| **K-Best SD** | $O(K \|\mathbb{A}\| N_t)$ | 接近 $N_r$ | **确定（流水友好）** | 4×4 高阶 QAM 近 ML 商用首选 |
| **OAMP / 深度展开** | $O(T N_t^2 N_r)$ | 接近 $N_r$ | 确定（固定 $T$ 层） | 超高负载 Massive MIMO / 6G 前沿 |

---

## 4. 软信息（LLR）生成：检测器与译码器的桥梁

现代无线系统都配了强大的 LDPC 或 Polar 信道译码，检测器的输出从来不是硬判决符号，而是每个编码比特 $b_m$ 的软似然比（LLR）。两种检测路线的 LLR 计算差异很大：

{{< figure src="/images/mimo/04_soft_llr_and_counter_hyp.svg" align="center" caption="图 4：线性无偏 MMSE 与 K-Best 列表球译码的软比特 LLR 生成及反假设缺失处理" >}}

- **线性无偏 MMSE**：每层经 $\tilde{x}_i = \hat{x}_i / \mu_i$ 解耦成标量 AWGN 后，方形 QAM 的 I/Q 两路可以独立拆分，直接用**分段线性近似**在 $O(\log_2 |\mathbb{A}|)$ 复杂度内算出所有比特的 Max-Log LLR，面积极小且数值极其稳定。
- **K-Best / 列表球译码**：在最终存活的 $K$ 条叶子路径中，按比特 $b_m = 0$ 和 $b_m = 1$ 分成两组，分别取最小欧氏距离做差：

$$
L(b_m) \approx \frac{1}{\sigma_n^2}\left(\min_{\mathbf{x}\in\mathcal{L}:\, b_m=0} \|\mathbf{y}-\mathbf{H}\mathbf{x}\|^2 - \min_{\mathbf{x}\in\mathcal{L}:\, b_m=1} \|\mathbf{y}-\mathbf{H}\mathbf{x}\|^2\right)
$$

这里藏着一个极易翻车的实战坑——**反假设缺失（Missing Counter-Hypothesis）**：如果最终保留的 $K$ 条路径里，某个比特 $b_m$ **全都是 `0` 或全都是 `1`**，那么另一个集合为空（最小距离为 $\infty$），算出来的 LLR 会变成“绝对确信”的无穷大！一旦这个比特恰巧判反，送进 LDPC 译码器就会瞬间锁死误块。工程上必配三类保护之一：**LLR 限幅（Clipping）**、**给缺失侧补一个保守的兜底距离（$d_{\min}^2 + \Delta_c$）**，或者采用 **单树搜索（STS）** 在遍历时同步为每个比特维护最优与反假设距离[^2]。

在极少数追求极限灵敏度的场景中，还会把 LDPC 输出的外信息再喂回检测器做 **迭代检测译码（IDD / Turbo-MIMO）**，可再抠出 1～2 dB 增益，但多轮迭代带来的时延与功耗代价使其通常只在低吞吐高可靠或特种通信中开启。

---

## 5. 工程实现中的关键问题

{{< figure src="/images/mimo/05_hw_matrix_solver_and_cwic.svg" align="center" caption="图 5：基带硬件矩阵求解选型与无误差传播的码字级 SIC（CWIC）" >}}

### 5.1 矩阵求逆的定点陷阱：Cholesky vs. Givens QR

小维度（2×2、4×4）求逆在浮点仿真里毫无区别，到了 **RTL 定点化** 却天差地别：
- 对 Gram 矩阵 $\mathbf{H}^H\mathbf{H} + \sigma_n^2\mathbf{I}$ 做 **Cholesky（$LDL^H$）分解** 运算量最少，但它显式乘出了 $\mathbf{H}^H\mathbf{H}$，相当于把信道矩阵的条件数**平方成了 $\kappa(\mathbf{H})^2$**！遇到强相关病态信道时，定点截断误差迅速放大，往往需要多开 3～5 bit 内部位宽。
- 直接对增广矩阵 $\begin{bmatrix}\mathbf{H} \\ \sigma_n\mathbf{I}\end{bmatrix}$ 做 **Givens 旋转 QR 分解**，完全绕开了平方操作，数值动态范围始终维持在 $\kappa(\mathbf{H})$，不仅省位宽还直接兼顾了 K-Best / SIC 所需的 $\mathbf{R}$ 矩阵。

### 5.2 Massive MIMO 大维求解：信道硬化与迭代线性求解器

到了基站侧 64T64R 甚至 128T128R 上行接收，如果并发 16～32 个用户层，精确求逆 $O(N_t^3)$ 的算力与面积会急剧膨胀。好在当 $N_r \gg N_t$ 时，**信道硬化（Channel Hardening）** 使得 Gram 矩阵 $\mathbf{H}^H\mathbf{H}$ 趋近于对角占优——此时线性 MMSE 已经非常接近 ML，而且完全可以用 **$O(N_t^2)$ 的迭代线性求解器** 替代直接求逆：如 **共轭梯度（CG）**、**Gauss-Seidel（GS）** 或 **Neumann 级数展开**，只需 2～4 次迭代就能逼近精确 MMSE 解。只有当并发用户数逼近天线数（高负载强相关）时，才需要考虑 **OAMP** 等迭代消息传递算法。

### 5.3 频域子载波复用与 CSI 误差对角加载

OFDM 宽带系统动辄上千个子载波，逐 RE 算一次 Cholesky 分解功耗惊人。工程上通常利用信道与干扰在频域的平滑性做 **PRB / PRG 级矩阵复用**：一个 PRB（12 个子载波）甚至相邻数个 PRB 内共享同一份 $\mathbf{R}_{nn}$ 与白化矩阵 $\mathbf{L}^{-1}$，只在多径极其剧烈时收窄复用粒度。

此外，实际接收机拿到的永远是带估计误差的 $\hat{\mathbf{H}} = \mathbf{H} + \Delta\mathbf{H}$，而不是完美 CSI。在构造 MMSE 权重时，务必把信道估计误差方差 $\sigma_e^2$ 并入对角加载项（$\sigma_n^2 + \sigma_e^2$），否则高 SNR 下检测器会“盲目信任”不完美的 $\hat{\mathbf{H}}$，反而引入噪声放大与过度自信的 LLR。

### 5.4 秩自适应（RI）与无误差传播的码字级 SIC（CWIC）

- **宁可降秩也别硬扛满秩**：当 4×4 信道条件数恶化到严重病态时，强行开 4 层复用往往不如发射端根据 UE 上报的 **秩指示（RI）** 主动降到 2 层配合高阶调制，吞吐更高且检测功耗更低。
- **码字级 SIC（CWIC）抑错传与代价权衡**：传统符号级 SIC 在未译码前就做硬判决消除，很容易出错传。而在多码字场景下，接收机可**可选启用** CRC 门控的 **CWIC**：先检测并完整做完强码字的 LDPC 译码，**只有通过 CRC-24 校验后**，才将其重新编码调制、精确重构干扰并从 $\mathbf{y}$ 中减去，再重新检测其余码字；若 CRC 未过则直接跳过消除，避免误差传播。这属于接收机厂商的可选增强特性（非协议强制），常见于 **gNB 上行 MU-MIMO**（不同终端各自独立码字与 CRC）、**8R CPE / FWA 下行 Rank 5～8 双码字**（按 3GPP TS 38.211 / TS 38.212[^3] 规定，5G NR PDSCH 的 Rank 1～4 为单码字、Rank 5～8 为双码字）以及 **LTE 双码字下行**。代价也很明确：必须先等完一轮完整的 LDPC 译码与重编码才能启动后续检测，在紧凑的 HARQ 时序预算下会引入显著的额外时延与缓存开销。

---

## 6. 常见无线制式的典型方案

{{< figure src="/images/mimo/06_mimo_detection_by_standard.svg" align="center" caption="图 6：5G NR UE、5G NR gNB Massive MIMO 与 Wi-Fi 6/7 的典型 MIMO 检测落地架构" >}}

- **5G NR 终端侧（UE 下行 PDSCH，典型 2T4R / 4T4R）**：面对满秩强相关信道与邻区干扰，主流基带采用**按秩分档**的混合架构。普通 2T4R / 4T4R 手机受限于接收天线数，物理上限为 Rank 4（单码字）：Rank 1～2 使用 **MMSE-IRC** 或极低成本的 **2-Layer Exact QR-ML**；Rank 3～4 主力仍为白化 **MMSE-IRC**，部分旗舰芯片在病态或高 MCS 下动态切入 **K-Best SD（$K = 8\sim 16$）**。只有具备 8 接收天线的 **CPE / FWA** 终端在接收 Rank 5～8 双码字时，才可在时延预算允许的前提下可选启用 CRC 门控的 **CWIC**。
- **5G NR 基站侧（gNB 上行 PUSCH，64T64R Massive MIMO）**：得益于 $N_r \gg N_t$ 的信道硬化效应，线性 **MMSE-IRC** 已经逼近最优性能。工程重点不在上树搜索，而在高效的 **$\mathbf{R}_{nn}$ 估计**（复用空置 CDM 组/导频残差）以及 **Cholesky / CG / Gauss-Seidel** 大维矩阵求解流水线；对于强弱用户差异大的 **MU-MIMO** 调度，还可按需叠加逐用户的 **CWIC** 消除已通过 CRC 用户的干扰。
- **Wi-Fi 6/7（802.11ax/be，最宽 320 MHz，4096-QAM）**：由于 Wi-Fi 普遍启用显式 CSI 反馈的 **TX SVD 波束赋形**，等效信道矩阵条件数本来就很好，因此低功耗的 **无偏 MMSE** 是绝对主力（部分高端 AP/芯片在未开波束赋形或高 MCS 2×2/4×4 下可选裁剪版 K-Best），后端配套精细的 12-bit 4096-QAM 分段线性 LLR 映射。
- **前沿演进（OAMP 与深度展开网络）**：针对未来 6G 超高负载阵列或非理想失真信道，模型驱动的深度展开网络（如 **OAMP-Net / MMNet**）将迭代检测展开为少量可学习层，每层仅几个标量参数，兼顾可解释性与确定延迟，是目前 3GPP Rel-19/20 AI/ML 空口最受关注的研究方向之一。

> [!TIP] OFDM-MIMO 检测工程联调 5 条速查原则
> 1. **先验无偏缩放再跑 QAM**：高阶调制（64/256/1024-QAM）若在低中 SNR 下出现异常高的误块率，第一步先检查 MMSE 输出是否忘了除以 $\mu_i$，以及后验 SINR 是否误用成 $1/\sigma_n^2$。
> 2. **IRC 必验非对角干扰场景**：只跑 AWGN 验证不了 $\mathbf{R}_{nn}$ 白化链路的正负号、共轭转置和矩阵对齐；务必灌入至少 1 路强相关有色干扰确认增益确实为正。
> 3. **定点化重点盯住高条件数用例**：用刻意构造的高相关信道（相关系数 $\ge 0.9$）压测 Cholesky 求解器，确认是否溢出、丢失正定性或需要上调对角加载下限。
> 4. **K-Best 联调必查反假设缺失**：在极高 SNR 下抓出 LLR 分布，若出现大量异常饱和极大值且偶发单包死锁不收敛，重点检查缺失反假设的兜底和限幅策略。
> 5. **把 CSI 误差并入加载项**：相比理想信道仿真，现网实测或接入真实信道估计模块后若高 SNR 性能反降，优先检查 $\sigma_e^2$ 是否已计入 MMSE 的正则化项。

[^1]: Z. Guo and P. Nilsson, *Algorithm and implementation of the K-best sphere decoding for MIMO detection*, IEEE JSAC, vol. 24, no. 3, pp. 491–503, 2006.
[^2]: C. Studer, A. Burg, and H. Bölcskei, *Soft-output sphere decoding: algorithms and VLSI implementation*, IEEE JSAC, vol. 26, no. 2, pp. 290–300, 2008.
[^3]: 3GPP TS 38.211, *NR; Physical channels and modulation*; 3GPP TS 38.212, *NR; Multiplexing and channel coding*.
