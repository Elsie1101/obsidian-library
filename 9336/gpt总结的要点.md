# Chapter 2
## **Wireless Coding and Modulation (Part II - Physical Layer Fundamentals)**

### 1. 基本波形要素

- **正弦波公式**：
    
    Asin⁡(2πft+θ)A \sin(2\pi f t + \theta)Asin(2πft+θ)
    - AAA：振幅（Amplitude） → 波的高度
        
    - fff：频率（Frequency） → 每秒完成周期数，单位 Hz
        
    - θ\thetaθ：相位（Phase） → 相对参考点的偏移量
        
    - ttt：时间
        
- **关键特性**：
    
    - **周期 (T)**：T=1/fT = 1/fT=1/f
        
    - **一个完整模式**：称为一个 **cycle（周期）**
        
    - 波是 **循环的 (cyclic)**，不断重复
        

### 2. 振幅、频率、相位的影响

- **振幅**：波的高度（如图2(b) → 振幅变小，波形矮）。
    
- **频率**：周期数量（如图2(c) → 频率加倍，周期更多）。
    
- **相位**：波的起点位置不同（如图2(d) → 相位偏移 π/4\pi/4π/4）。
    

### 3. 相位与I/Q表示

- **相位**可分解为 **正弦 (Sine)** 和 **余弦 (Cosine)** 分量：
    
    sin⁡(2πft+θ)=Isin⁡(2πft)+Qcos⁡(2πft)\sin(2\pi ft + \theta) = I \sin(2\pi ft) + Q \cos(2\pi ft)sin(2πft+θ)=Isin(2πft)+Qcos(2πft)
- 其中：
    
    - **I** = In-phase component
        
    - **Q** = Quadrature component
        
- 在二维平面上用 **I-Q 图** 表示，幅度=向量长度，相位=向量角度。
    

### 4. 波长 (Wavelength, λ)

- **定义**：两个相同相位点之间的空间距离。
    
- **公式**：
    
    λ=cT=cf\lambda = cT = \frac{c}{f}λ=cT=fc​
    - ccc：传播速度（光速≈ 3×1083\times10^83×108 m/s，声速≈343 m/s）
        
- **特性**：波长与频率成 **反比**。
    
- **例子**：
    
    - 2.5 GHz 电磁波：λ=12\lambda = 12λ=12 cm
        
    - 5 mm 波长：频率 = 60 GHz
        

### 5. 时间域与频率域

- **时间域**：波随时间的变化（波形图）。
    
- **频率域**：波由哪些频率成分组成（频谱图）。
    
- **变换工具**：傅里叶变换 (Fourier Transform)
    
    - **时域 → 频域**：将波分解为不同频率分量
        
    - **频域 → 时域**：合成还原成波形
        
- **图示**：
    
    - 单一频率的正弦波 → 频域中一个脉冲
        
    - 叠加不同频率的波 → 频域中多个脉冲
        

---

✅ **核心理解**：

- 无线信号本质是 **正弦波**（电磁波）。
    
- 三要素：**频率 (f)、振幅 (A)、相位 (θ)** → 可以调制来承载信息。
    
- **波长 λ** 决定空间传播特性，λ = c/f。
    
- **傅里叶变换**连接时间域与频率域，是分析无线信号的基础。

### 3. Electromagnetic Spectrum (电磁频谱)

- **电磁波**：由电流或电能产生，可在空气或真空中传播。
    
- **频率范围**：10 Hz ~ 300 THz。
    
- **频谱 (Spectrum)**：有限的自然资源，用于通信，受政府管制 (FCC/ACMA)。
    
- **分配方式**：
    
    - 政府用途：雷达、军事、科研
        
    - 商业用途：运营商获得频谱牌照
        
    - **免授权频段 (License-exempt)**：如 2.4 GHz Wi-Fi，可免费用，但功率受限（如 Wi-Fi ≤ 100 mW）
        
- **常见免授权频段**：
    
    - 433 MHz → 车钥匙
        
    - 900 MHz → 物联网
        
    - 2.4 GHz → Wi-Fi, 微波炉
        
    - 5.2/5.8 GHz → Wi-Fi, 无绳电话
        

---

### 4. Decibels (分贝，dB)

- **功率在传播中衰减 (attenuation)**，需用对数刻度表示。
    
- **公式**：
    
    dB=10log⁡10(PinPout)dB = 10 \log_{10}\left(\frac{P_{in}}{P_{out}}\right)dB=10log10​(Pout​Pin​​)
- **绝对功率单位：dBm**
    
    dBm=10log⁡10(power in mW)dBm = 10 \log_{10}(\text{power in mW})dBm=10log10​(power in mW)
- **例子**：
    
    - 功率减半 → 3 dB
        
    - 100 mW → 20 dBm
        
    - 1 mW → 0 dBm
        
- **信噪比 (SNR)**：
    
    SNR=10log⁡10(PsignalPnoise) (dB)SNR = 10 \log_{10}\left(\frac{P_{signal}}{P_{noise}}\right) \, (dB)SNR=10log10​(Pnoise​Psignal​​)(dB)

---

### 5. Coding Terminology (编码术语)

- **Symbol**：最小信号单元，带有幅度/频率/相位。
    
- **Baud Rate**：每秒传输的符号数。
    
- **Data Rate**：每秒传输的比特数（bps）。
    
    - 二进制信号：1 符号 = 1 比特
        
    - M 进制信号：1 符号 = log⁡2M\log_2 Mlog2​M 比特
        

---

### 6. Modulation (调制)

- **三种调制方式**：
    
    - ASK（幅移键控）
        
    - FSK（频移键控）
        
    - PSK（相移键控）
        
- **BPSK**：相位两种取值（0°, 180°）→ 1 比特/符号
    
- **QPSK**：相位四种取值（0°, 90°, 180°, 270°）→ 2 比特/符号
    

---

### 7. QAM (正交幅度调制)

- **结合幅度 + 相位调制**，提升数据率。
    
- **星座图 (Constellation diagram)** 表示不同组合。
    
- 例子：
    
    - 2-QAM（二进制）：1 幅度 × 2 相位 = 2 种 → 1 bit/符号
        
    - 4-QAM（QPSK）：1 幅度 × 4 相位 = 4 种 → 2 bit/符号
        
    - 16-QAM：3 幅度 × 12 相位 = 16 种 → 4 bit/符号
        
- **现代系统**：4G (256-QAM)，5G/WiFi 6 (1024-QAM)。
    

---

### 8. Channel Capacity (信道容量)

- **Nyquist 定理**（无噪声）：
    
    C=2Blog⁡2M(bps)C = 2B \log_2 M \quad (bps)C=2Blog2​M(bps)
- **Shannon 定理**（有噪声）：
    
    C=Blog⁡2(1+SN)(bps)C = B \log_2(1 + \frac{S}{N}) \quad (bps)C=Blog2​(1+NS​)(bps)
    - S：信号功率，N：噪声功率
        
- **对比**：Nyquist → 符号数限制，Shannon → 噪声限制。
    

---

### 9. Hamming Distance and Error Correction

- **汉明距离**：两个码字中不同位的数量。
    
- **用途**：
    
    - 检测错误：需要至少 d≥x+1d \geq x+1d≥x+1
        
    - 纠正错误：需要至少 d≥2x+1d \geq 2x+1d≥2x+1
        
- **例子**：
    
    - 011011 vs 110001 → 汉明距离 = 3
        
- **错误检测与纠正**：基于码字（codeword），冗余比原始数据长。
    

---

### 10. Multiple Access Methods (多址接入方式)

- **TDMA**：时分多址（不同时间片）
    
- **FDMA**：频分多址（不同频段）
    
- **CDMA**：码分多址（不同编码）
    
- **核心思想**：共享有限频谱，避免干扰。
    

---

✅ **核心串联理解**：

- 信号调制方式（ASK/FSK/PSK/QAM）决定 **数据率**。
    
- 频谱资源有限，需用 **多址接入** 来共享。
    
- **容量上限** 由 **Nyquist（符号数）** 和 **Shannon（信噪比）** 决定。
    
- 为保证可靠通信，需要 **纠错码（Hamming Distance）**。

### 11. Spread Spectrum (扩频技术)

- **目的**：把信号扩展到更宽的带宽，提高安全性、抗干扰能力、防止窃听，也用于 CDMA。
    
- **两种方法**：
    
    1. **FHSS (Frequency Hopping Spread Spectrum)**
        
        - 发送端和接收端按照相同的随机序列快速切换频率。
            
        - 难以干扰/窃听（蓝牙用 FHSS，每秒跳频1600次）。
            
    2. **DSSS (Direct Sequence Spread Spectrum)**
        
        - 用长序列码（扩频码）对数据比特进行 XOR → 变成长码字。
            
        - 信号带宽远大于原始数据带宽。
            
        - 常用于 CDMA、军事通信（高保密）。
            

---

### 12. Doppler Shift (多普勒频移)

- **原理**：发送端/接收端移动 → 接收频率与发射频率不同。
    
    - 靠近 → 频率变高
        
    - 远离 → 频率变低
        
- **公式**：
    
    fd=vλ=vfcf_d = \frac{v}{\lambda} = \frac{vf}{c}fd​=λv​=cvf​
- **例子**：汽车以 120 km/h 移动，Wi-Fi 2.4 GHz → Doppler shift ≈ 267 Hz。
    

---

### 13. Doppler Spread (多普勒扩展)

- 移动物体接收到 **多个反射路径信号** → 频率扩展到两边。
    
- **公式**：
    
    Doppler Spread=2fd=2vλ\text{Doppler Spread} = 2 f_d = \frac{2v}{\lambda}Doppler Spread=2fd​=λ2v​

---

### 14. Coherence Time (相干时间)

- **定义**：信道保持不变的时间长度。
    
- 与 Doppler Spread **成反比**：
    
    Tc=1Doppler Spread=λ2vT_c = \frac{1}{\text{Doppler Spread}} = \frac{\lambda}{2v}Tc​=Doppler Spread1​=2vλ​
- **解释**：
    
    - 高速移动（大 Doppler spread） → 短相干时间
        
    - 低速移动 → 长相干时间
        

---

### 15. Duplexing (双工)

- **FDD (Frequency Division Duplex)**
    
    - 上行、下行用 **不同频率** → 可同时收发，全双工。
        
    - 需要配对频谱，利用率低。
        
- **TDD (Time Division Duplex)**
    
    - 上行、下行用 **同一频率**，但分时复用 → 半双工。
        
    - 资源共享灵活，常用于 4G/5G。
        

---

### 16. Summary (要点回顾)

1. 所有无线信号都是电磁波（电、无线电、光、X射线…）。
    
2. 频率和波长成反比 (λ=c/f\lambda = c/fλ=c/f)。
    
3. 无线通信频率主要在 100 kHz – 6 GHz（现已扩展至 60 GHz+）。
    
4. **容量上限**：Nyquist（无噪声），Shannon（考虑SNR）。
    
5. 功率：dBm（绝对值），dB（相对值/增益/损耗）。
    
6. dB 可加减，dBm 不可直接相加（需转 mW 再换算）。
    
7. 扩频 → 提高抗干扰，常见 FHSS & DSSS。
    
8. 多普勒效应影响频率，相干时间与速度成反比。
    
9. 双工：FDD（频率分开）、TDD（时间分开）。
    

---

## **章节后习题类型**

- **选择/判断题**：考公式理解（dB换算、Nyquist/Shannon容量、Doppler shift/spread）。
    
- **计算题**：常见考点：
    
    - 波长 λ=c/f\lambda = c/fλ=c/f
        
    - 频率 f=c/λf = c/\lambdaf=c/λ
        
    - dB & dBm 转换
        
    - SNR (dB) = 10 log10 (S/N)
        
    - Nyquist/Shannon capacity
        
    - Hamming distance 纠错能力
        
    - Doppler shift, spread, coherence time

# Chapter 3
## Wireless Signal Propagation — 总结归纳

### 1. 无线电信道 (Wireless Radio Channel)

- 无线信道是“开放”的 → 没有导向或保护，容易受干扰、衰减、多径等影响。
    
- 接收机是否能正确接收信号，取决于传播特性。
    

---

### 2. 天线 (Antennas)

- **类型**：
    
    - **Omni-directional**：各方向均匀辐射/接收。
        
    - **Directional**：能量集中在特定方向。
        
    - **Isotropic**：理论模型，各方向完全均匀，增益 = 0 dBi。
        
- **天线增益 (dBi)**：相对于 isotropic 天线的功率提升。
    
- **公式**：G(dBi)=10log⁡10(P/Piso)G(dBi) = 10 \log_{10} (P / P_{iso})G(dBi)=10log10​(P/Piso​)。
    

---

### 3. 反射、绕射、散射 (Reflection, Diffraction, Scattering)

- **Reflection**：大物体表面反射（如墙）。
    
- **Diffraction**：绕过障碍物边缘（如楼角）。
    
- **Scattering**：小物体或颗粒散射（如灯柱、灰尘、雨滴）。
    
- 这些效应可导致 **多径传播 (Multipath)**，可能增强或抵消信号。
    

---

### 4. 信道模型 (Channel Model)

- 信道响应 H(f)H(f)H(f)：输入信号 x(f)x(f)x(f) 经过信道，输出为：
    
    y(f)=H(f)x(f)+n(f)y(f) = H(f) x(f) + n(f)y(f)=H(f)x(f)+n(f)
    
    其中 n(f)n(f)n(f) 是噪声。
    
- 卷积 (convolution in time ↔ multiplication in frequency)。
    

---

### 5. 路径损耗 (Path Loss)

- 信号随距离衰减。
    
- **Friis 自由空间模型**：
    
    Pr=PtGtGr(λ4πd)2P_r = P_t G_t G_r \left( \frac{\lambda}{4 \pi d} \right)^2Pr​=Pt​Gt​Gr​(4πdλ​)2
- **dB 形式**：
    
    Pathloss(dB)=20log⁡10(d)+20log⁡10(f)−147.55Pathloss(dB) = 20\log_{10}(d) + 20\log_{10}(f) - 147.55Pathloss(dB)=20log10​(d)+20log10​(f)−147.55
- 特点：距离每增加 10 倍 → path loss 增加 **20 dB**。
    

---

### 6. 接收机灵敏度 (Receiver Sensitivity)

- 最小可检测信号强度，取决于 **噪声、带宽、调制方式**。
    
- 例如 Bluetooth：-70 dBm ~ -82 dBm。
    

---

### 7. 多径传播 (Multipath Propagation)

- 接收机可能同时接收到 **LoS (直射)** + **NLoS (反射/散射)** 信号。
    
- 可能带来：
    
    - **信号增强/抵消 (constructive/destructive)**
        
    - **时延差 (delay spread)** → 同一脉冲多个拷贝。
        

---

### 8. 码间干扰 (Inter-symbol Interference, ISI)

- 延迟过长时，前一个符号的残余能量进入下一个符号时间。
    
- 导致符号混叠 → 需要加长符号间隔或采用均衡技术。
    

---

### 9. 时延扩展 (Delay Spread)

- 定义：最早与最晚多径信号到达的时间差。
    
- 影响：限制最大传输速率，过大时会导致 ISI。
    

---

### 10. 双径传播模型 (2-ray Model, d4d^4d4 law)

- 同时考虑 **直射 + 地面反射**。
    
- **公式**：
    
    Pr=PtGtGr(hthrd2)2P_r = P_t G_t G_r \left( \frac{h_t h_r}{d^2} \right)^2Pr​=Pt​Gt​Gr​(d2ht​hr​​)2 Pathloss(dB)=40log⁡10(d)−20log⁡10(hthr)Pathloss(dB) = 40 \log_{10}(d) - 20\log_{10}(h_t h_r)Pathloss(dB)=40log10​(d)−20log10​(ht​hr​)
- 衰减速率更快：40 dB/decade。
    

---

### 11. 衰落 (Fading)

- **小尺度衰落 (small-scale fading)**：由多径引起，信号可能剧烈增强或减弱。
    

---

### 12. 阴影效应 (Shadowing)

- 大物体阻挡 LoS → 信号突然减弱。
    

---

### 13. 总路径损耗 (Total Path Loss)

- 受 **距离衰减 + 衰落 + 阴影** 综合影响。
    

---

### 14. MIMO (Multiple Input Multiple Output)

- **配置**：SISO, SIMO, MISO, MIMO。
    
- **两种主要增益**：
    
    - **Spatial Diversity**：冗余传输，提高可靠性 (diversity gain)。
        
    - **Spatial Multiplexing**：不同数据流并行，提高速率 (multiplexing gain)。
        
- **波束赋形 (Beamforming)**：用阵列天线定向发射，提高目标方向信噪比。
    

---

### 15. OFDM (Orthogonal Frequency Division Multiplexing)

- 把宽带信道分成多个正交子载波，每个子载波独立调制。
    
- 优点：抗频率选择性衰落，减少 ISI。
    

---

### 16. OFDMA (Orthogonal Frequency Division Multiple Access)

- 基于 OFDM 的多址接入技术。
    
- 不同用户动态分配子载波 → 提高频谱利用率。
    

---

### 17. 频率的影响 (Effect of Frequency)

- 高频率：衰减快、穿透差、受天气影响大，但带宽高、速率高。
    
- 低频率：覆盖远、穿透强，但带宽窄、干扰大。
    
- **Doppler shift** 随频率升高而变大 → 高频对高速移动更敏感。
    

---

### 18. 总结

- 天线辐射模式：全向、定向、各向同性。
    
- 路径损耗：Friis (d2d^2d2)，2-ray (d4d^4d4)。
    
- 多径效应：ISI、delay spread、fading、shadowing。
    
- 多天线技术：MIMO → diversity, multiplexing, beamforming。
    
- 调制/多址：OFDM, OFDMA。
    
- 频率选择：高频=高带宽低覆盖，低频=低带宽高覆盖。

# Chapter 4 + 5

## WiFi Basics — Summary & Key Points

### 1. **WiFi vs IEEE 802.11**

- **WiFi** = Wireless Fidelity → 由 **WiFi Alliance** 认证。
    
- **802.11** = IEEE 标准（定义无线局域网的协议层）。
    
- WiFi Alliance 确保不同厂商设备兼容（互操作性）。
    

---

### 2. **IEEE Numbering System**

- IEEE 802 定义了局域网协议族。
    
    - **802.3**: Ethernet
        
    - **802.11**: WiFi
        
    - **802.1**: Bridging & Management
        
- “802.11x”中的字母代表版本或修订，如 802.11a/b/g/n/ac/ax。
    
    - WiFi 4 → 802.11n
        
    - WiFi 5 → 802.11ac
        
    - WiFi 6 → 802.11ax
        
    - WiFi 7 → 802.11be
        

---

### 3. **802.11 Features**

- 原始速率：1–2 Mbps
    
- 后续速率：11、54、108、200 Mbps
    
- **License-exempt spectrum**：ISM（免许可频段）
    
- 使用扩频技术：**DS（Direct Sequence）** 或 **FH（Frequency Hopping）**
    
- 另有红外版本（850–900 nm）
    

---

### 4. **ISM Bands**

- 工业、科学与医疗频段（Industrial, Scientific, Medical）
    
- 主 WiFi 频段：
    
    - 2.4 GHz：老版本（22 MHz channel）
        
    - 5 GHz：新版本（20 MHz channel）
        
    - 6 GHz（WiFi 6E+）
        
    - 60 GHz（802.11ad/ay）
        

---

### 5. **WiFi Channels**

- **2.4 GHz band**：14 个信道（22 MHz 间隔，只有 1,6,11 不重叠）
    
- **5 GHz band**：20 MHz 信道，不重叠。
    
- **DFS（Dynamic Frequency Selection）**：检测雷达后自动切换信道。
    

---

### 6. **Physical Layers**

- 1997：扩频（1–2 Mbps）
    
- 1999：802.11a（OFDM, 54 Mbps, 5 GHz）
    
- 2003：802.11g（OFDM, 54 Mbps, 2.4 GHz）
    
- 之后：OFDM 仍是主流物理层。
    

---

### 7. **Hidden Node Problem**

- 节点 A 与 B、B 与 C 能听见，但 A 与 C 互相听不见 → 碰撞。
    
- **解决方案：RTS/CTS 四步握手**（Ready-To-Send / Clear-To-Send）
    

---

### 8. **Collision Avoidance (CA)**

- 使用 **4-way Handshake (RTS, CTS, DATA, ACK)**。
    
- 与以太网的碰撞检测（CD）不同。
    

---

### 9. **Medium Access Control (MAC)**

- CSMA/CA + RTS/CTS 协同工作。
    
- 只有信道空闲时才可启动握手。
    
- ACK 确认包保证可靠性。
    

---

### 10. **802.11 Priorities (IFS)**

- 三种优先级间隔：
    
    - **SIFS (Short IFS)**：最短 → 控制帧（ACK, RTS, CTS）
        
    - **PIFS (PCF IFS)**：中间 → 时间关键帧
        
    - **DIFS (DCF IFS)**：最长 → 普通数据帧
        
    - 一般关系：`DIFS = SIFS + 2×SlotTime`
        

---

### 11. **PCF & DCF**

- **PCF (Point Coordination Function)**：无竞争周期，AP 轮询 → 实时服务。
    
- **DCF (Distributed Coordination Function)**：竞争式访问 → 普通数据。
    

---

### 12. **Backoff Mechanism**

- 防止单个节点占用信道。
    
- 参数：
    
    - **CW (Contention Window)**：竞争窗口
        
    - **BO (Backoff)**：随机退避时间
        
    - **NAV (Network Allocation Vector)**：虚拟载波监听
        
- 若冲突未确认，则 CW 翻倍：  
    `CW = min(2×CW + 1, CWmax)`
    

---

### 13. **Virtual Carrier Sense (NAV)**

- 每个帧都包含 Duration 字段 → 指示信道占用时长。
    
- 节点在此期间休眠节能。
    

---

### 14. **Frame Format**

- 包含 9 个主要字段：Frame Control, Duration, Addr1–4, SeqCtrl, Info, CRC。
    
- WiFi 使用 **四个地址字段**（比以太网多）：To DS / From DS 位决定含义。
    

---

### 15. **Power Management**

- AP 与终端协同的省电机制（节点可休眠）：
    
    - Beacon 包中的 **TIM (Traffic Indication Map)** 通知节点有无待收数据。
        
    - 节点可发送 **PS-Poll** 向 AP 索取缓存数据。
        

---

### 16. **Summary**

1. 早期扩频 → 新版 OFDM。
    
2. 2.4GHz 信道多数重叠，5GHz 基本不重叠。
    
3. 使用 SIFS/PIFS/DIFS 控制优先级。
    
4. 帧结构有四个地址。
    
5. 支持省电模式。
    

---

### 🧩 Key Formulas & Examples

|名称|计算公式|示例|
|---|---|---|
|**DIFS**|SIFS + 2×SlotTime|10µs + 2×20µs = 50µs|
|**CW 更新**|CW = min(2×CW + 1, CWmax)|CWmin=3→7→15→31...|
|**RTS Duration**|RTS + CTS + DATA + ACK + 3×SIFS|10 + 10 + 250 + 25 + 30 = 325µs|
## Chapter 5 — Mainstream WiFi Standards

### Overview

- WiFi 于 1997 年问世（2 Mbps），到 2020 年已达 9.6 Gbps。
    
- 标准演进：
    
    |Version|IEEE|Max Rate|Key Feature|
    |---|---|---|---|
    |WiFi 1|802.11 (1997)|2 Mbps|DSSS|
    |WiFi 2|802.11b (1999)|11 Mbps|CCK modulation|
    |WiFi 3|802.11a/g (1999/2003)|54 Mbps|OFDM|
    |WiFi 4|802.11n (2009)|600 Mbps|MIMO, Channel bonding|
    |WiFi 5|802.11ac (2013)|~7 Gbps|MU-MIMO, 256 QAM|
    |WiFi 6|802.11ax (2020)|~9.6 Gbps|OFDMA, 1024 QAM|
    |WiFi 7|802.11be (2024 est.)|~30 Gbps|320 MHz, 16×16 MIMO|
    

---

## 🌐 1. Data Rate Formula

Data Rate=Symbol Rate×Bits per Symbol\text{Data Rate} = \text{Symbol Rate} \times \text{Bits per Symbol}Data Rate=Symbol Rate×Bits per Symbol

- **Symbol rate** 取决于物理层（PHY）方式与信道带宽。
    
- **Bits per symbol** 由调制方式 (M-ary modulation) 决定，log⁡2M\log_2 Mlog2​M。
    
- OFDM 与 DSSS 是两大主要扩频机制。
    

---

## 🧩 2. DSSS (Direct Sequence Spread Spectrum)

- 每个符号由多“chips”组成 → 提高抗干扰性。
    
- 示例：
    
    - 802.11 → 1 Mbps (BPSK)
        
    - 802.11b → 11 Mbps (CCK, 8 bits/symbol)
        
- **示例计算**  
    1.375 Msps×8=11 Mbps1.375 \text{ Msps} × 8 = 11 \text{ Mbps}1.375 Msps×8=11 Mbps
    

---

## ⚙️ 3. OFDM (Orthogonal Frequency Division Multiplexing)

- 由 802.11a 起引入，使用多子载波并行传输。
    
- 信道分为：
    
    - **Data subcarriers**
        
    - **Pilot subcarriers**（校准信道）
        
    - **Guard subcarriers**（防干扰）
        
- 数据速率由以下决定：
    
    Data bits per OFDM symbol=Coding rate×log⁡2M×Ndata\text{Data bits per OFDM symbol} = \text{Coding rate} × \log_2 M × N_\text{data}Data bits per OFDM symbol=Coding rate×log2​M×Ndata​

---

## 🔑 4. 影响数据速率的五大参数

|Parameter|作用|
|---|---|
|**Modulation**|每符号承载的比特数（BPSK/QPSK/16QAM/64QAM/256QAM）|
|**Coding Rate**|纠错效率，典型值 1/2、2/3、3/4、5/6|
|**Guard Interval**|较短的 GI 提高符号速率|
|**Channel Width**|更宽信道（20→40→80→160 MHz）提高吞吐量|
|**MIMO Streams**|多天线并行传输，线性提升速率|

---

## 📶 5. 802.11a (1999)

- 首次使用 **OFDM**，频段：5 GHz，最大 54 Mbps。
    
- 64 子载波，其中 48 为数据。
    
- 编码速率：1/2、2/3、3/4。
    
- **调制与速率表（节选）**
    
    |Modulation|Coding|Bits/subcarrier|Data Rate (Mbps)|
    |---|---|---|---|
    |BPSK|1/2|48|6|
    |QPSK|3/4|96|18|
    |64QAM|3/4|288|54|
    

---

## 📡 6. 802.11g (2003)

- 在 2.4 GHz 实现 OFDM（与 a 兼容）。
    
- 最大 54 Mbps。
    
- 向下兼容 802.11b（CCK）。
    

---

## 🎯 7. 802.11e (2005)

- **QoS (Quality of Service)** 引入。
    
- 新机制：
    
    - **EDCF (Enhanced Distributed Coordination Function)** → 4 优先级队列。
        
    - **Frame bursting** → TXOP 连续发送。
        
    - **Direct link** → 同一 BSS 内站间直接通信（减少延迟）。
        

---

## 🚀 8. 802.11n (2009) — WiFi 4

最大 600 Mbps（首次重大跃升）。  
五大技术改进：

1. **MIMO (4×4)** → 多独立流并行传输。
    
2. **Coding overhead reduction** → 由 3/4 提升至 5/6（↑11%）。
    
3. **Reduced Guard Interval (GI)** → 800 ns → 400 ns（↑11%）。
    
4. **Channel bonding** → 20 MHz × 2 = 40 MHz。
    
5. **Frame aggregation** → 多帧合并，减少 MAC 开销。
    

示例计算结果：

- 4 MIMO × 5/6 × 64QAM × 108 子载波 × 40 MHz → **600 Mbps**
    

---

## ⚡ 9. 802.11ac (2013) — WiFi 5

- 最高速率：**6.9 Gbps**
    
- 主要增强：
    
    - **更宽信道：80 MHz / 160 MHz**
        
    - **更高调制：256 QAM**
        
    - **MU-MIMO**（多用户 MIMO）
        
    - 最多 8 streams
        

示例：  
单流：866.7 Mbps  
双流：1.73 Gbps  
八流：6.9 Gbps

---

## 🌍 10. 802.11ax (2020) — WiFi 6

- 支持 2.4 & 5 GHz 双频。
    
- 核心创新：
    
    1. **OFDMA**：频率资源块分配给不同用户（类似 5G）。
        
    2. **MU-MIMO** 扩展至上下行。
        
    3. **1024 QAM** 调制（↑25%）。
        
    4. **更多子载波**（20 MHz → 234，160 MHz → 1960）。
        
    5. **可变 Guard Interval**（0.8, 1.6, 3.2 µs）。
        

示例计算：  
8 streams × 1024 QAM × 160 MHz × 0.8 µs → **9.6 Gbps**

---

## 🧠 11. 802.11be (2024) — WiFi 7 (预计)

- 预计最高速率 **30 Gbps**。
    
- 技术：
    
    - **320 MHz 超宽信道**
        
    - **16×16 MIMO**
        
    - **Multi-Link Operation (MLO)**：多频段并行
        
    - **4096 QAM**
## 🧾 Key Takeaways

1. **OFDM** 是 WiFi 数据速率演进的核心。
    
2. **五大参数调优（调制、编码、GI、带宽、MIMO）** 决定性能。
    
3. **WiFi 6 → 多用户 OFDMA + 1024 QAM**。
    
4. **WiFi 7 → 16×16 MIMO + 320 MHz + 4096 QAM**。

# Chapter 6

### **6.1 Introduction**

- 主流 WiFi（2.4 GHz / 5 GHz / 6 GHz） vs. Niche WiFi（<1 GHz 与 60 GHz）
    
- IEEE 扩展标准：802.11af、802.11ah、802.11ad/ay
    
    - **802.11af** → 700 MHz（TV White Space）
        
    - **802.11ah (HaLow)** → 900 MHz（IoT）
        
    - **802.11ad/ay** → 60 GHz（短距高速）
        

---

## **Part 1 – 802.11af (White-Fi)**

|段落|内容|
|---|---|
|**1.1 Over-the-Air TV Channels**|介绍 VHF/UHF 电视频段（30 MHz–30 GHz）与频道划分；700 MHz 波段由电视模拟信号腾空。|
|**1.2 Digital TV**|模拟→数字转换带来“Digital Dividend”，释放大量 TV 频谱。|
|**1.3 Spectral White Spaces**|“White Space”= 未分配或未充分使用频段；可动态使用。|
|**1.4 TVWS Database (GDB)**|第三方维护的地理数据库：记录可用频道、注册设备、同步信息。|
|**1.5 Database Operation**|引入 **RLSS**（本地缓存）与 **RLOP** （查询协议）。|
|**1.6 RLOP**|使用 CSM ( Channel Schedule Management ) 实现信道分配与确认。|
|**1.7 PAWS**|通用白频访问协议：Master / Slave 模型。|
|**1.8 Channels and Data Rates**|基本通道 = 6 MHz；支持 2/4 bonding ( 12 MHz or 24 MHz )；最高 ≈ 426.7 Mbps ( 4 streams × 4 bonded channels )。|

---

## **Part 2 – 802.11ah (HaLow)**

|段落|内容|
|---|---|
|**2.1 Sample Applications**|适用于 IoT / NAN / 城市监控 / 智能电表等。|
|**2.2 PHY**|在 802.11ac 基础上降速 10× 以延长符号周期；支持 1/2 MHz 信道；MCS10 为新调制方案。|
|**2.3 MAC**|为 IoT 设计的新机制：  <br> • Large number of devices (AID)  <br> • Relays  <br> • Enhanced Power Savings  <br> • Speed Frame Exchange|
|**2.4 MAC Protocol Versions**|旧 PVO vs 新 PV1；PV1 适合 IoT 。|
|**2.5 Short MAC Header**|减少 Header 长度 36 → 10 字节，节省 ~624 bytes/day。|
|**2.6 Null Data Packet (NDP)**|去掉 MAC Header 以减少开销。|
|**2.7 Speed Frame Exchange**|双向传输 (BDT)：减少等待与 ACK 开销。|
|**2.8 Types of Stations**|TIM / Non-TIM / Unscheduled stations。|
|**2.9 Page Segmentation**|把 TIM 分段广播，减少 Beacon 大小。|
|**2.10 Channel Access for TIM**|分配 slot 时使用 DCF；低负载近似 TDMA。|
|**2.11 RID (Response Indication Defer)**|替代 NAV 的新虚拟载波侦听机制。|
|**2.12 Power Enhancements**|三种节能机制：Page Segmentation + RAW + TWT。|
|**2.13 Hierarchical AID**|16 bit 层级标识符 → 支持 ~21 K stations。|
|**2.14 RAW (Restricted Access Window)**|按组分配时隙 → 减少冲突；支持 TIM stations 的 slot 调度。|
|**2.15 Other RAWs**|扩展形式：Periodic / Sounding / Power Mgmt / Non-TIM / Triggering。|
|**2.16 Target Wake Time (TWT)**|非 TIM station 可设置唤醒周期 → 进一步节能。|

---

## 📘 小结：Niche WiFi 标准对比

|特性|**802.11af (White-Fi)**|**802.11ah (HaLow)**|**802.11ad/ay (WiGig)**|
|---|---|---|---|
|频段|TV White Space (700 MHz)|900 MHz|60 GHz|
|目标|农村/长距/低频|IoT / 低功耗 / 大连接|短距 / 多 Gbps 传输|
|信道带宽|6 / 12 / 24 MHz|1 / 2 / 4 / 8 / 16 MHz|2.16 GHz|
|数据率|最高 426.7 Mbps|~150 kbps–78 Mbps|数 Gbps|
|调制|256-QAM (OFDM)|BPSK–256-QAM (MCS10 for low rate)|QPSK–64-QAM (SC/OFDM)|
|应用|宽覆盖、农村宽带|智能城市、IoT|VR / 数据中心 / 室内高速传输|

# Chapter 7+8
### 📘 **章节要点总结**

#### 1. 起源与概念

- 蜂窝网络用**六边形单元格（cells）**划分区域，以有限频谱实现全国覆盖。
    
- 每个单元格可重复使用相同频率，只要两者之间距离足够远（frequency reuse）。
    

#### 2. 早期部署

- FCC 1981 年分配 40 MHz 频谱（800 MHz 段），分成 A/B 两个运营商。
    
- 采用 **FDD（Frequency Division Duplexing）** 上/下行各 30 kHz。
    

#### 3. 基站类型

- 宏站（Macro）、微站（Micro）、皮站（Pico）、家庭基站（Femto），外加移动式 CoW (Cell on Wheels)。
    
- 用于不同覆盖范围：宏 ≈ 1 km，微 < 1 km，皮 ≈ 200 m，家庭 ≈ 10–100 m。
    

#### 4. Cell Geometry and Reuse

- 规则几何形状：等边三角形、正方形、正六边形；六边形最常用。
    
- **重用因子 N = I² + J² + I J**；常见 N = 4, 7, 12, 19。
    
- **重用比 D/R = √(3 N)**。
    
- 例：R = 1 km, N = 12 → D = 6 km。
    

#### 5. 频谱与小区聚类

- 每簇 N 个小区共用总信道数 T。
    
    - 每小区信道数 K = T / N。
        
- 频率复用标记 N × S × K（簇大小 × 扇区数 × 每扇区信道数）。
    
- 扇区化减少同频干扰。
    

#### 6. Fractional Reuse and Handoff

- **分数频率复用（FFR）**：边缘区和中心区使用不同频率，减少边界干扰。
    
- **切换（Handoff）**：用户移出当前小区时转接至新 BS；需保留 guard channel 支持正在进行的通话。
    

#### 7. 示例计算

- 用户数计算：
    
    用户数=小区带宽每用户带宽=3.5 MHz10 kHz=350\text{用户数} = \frac{\text{小区带宽}}{\text{每用户带宽}} = \frac{3.5\text{ MHz}}{10\text{ kHz}} = 350用户数=每用户带宽小区带宽​=10 kHz3.5 MHz​=350
- TDMA 帧长 10 ms → 每用户 1 ms 时隙。
    

#### 8. 蜂窝代际演进

|代|主要特征|接入方式|示例标准|
|---|---|---|---|
|1G|模拟语音|FDMA|AMPS, TACS|
|2G|数字语音|TDMA|GSM, D-AMPS|
|2.5G|语音+数据|TDMA/CDMA|GPRS, EDGE|
|3G|语音+高速数据|CDMA|WCDMA, CDMA2000|
|3.5G|更高速|HSPA, HSPA+||
|4G|全IP高速|OFDMA+MIMO|LTE, WiMAX|
|5G|超高速+低延迟+海量连接|IP-based|NR|

#### 9. GSM 架构

- 核心组件：
    
    - **ME**（手机）+ **SIM**（身份模块）
        
    - **BTS** 基站收发器
        
    - **BSC** 基站控制器
        
    - **MSC** 移动交换中心（含 HLR、VLR、AuC、EIR）

## 📘 Chapter 7 概要：Cellular Networks

### 1️⃣ 基本概念与结构

- 蜂窝网络将覆盖区划分为 **cell**（单元格），常用 **六边形模型**。
    
- 相邻 cell 不能使用相同频率，形成 **cluster**（簇）。
    
- **复用因子 N = I² + J² + IJ**，典型值：4、7、12、19。
    
- **重用比 D/R = √(3N)** → D = R√(3N)。
    
- R = cell radius，D = 同频 cell 中心距。
    

---

### 2️⃣ 频率复用与扇区化

- 扇区化：每 cell 分成若干 sector （常见 3 个），减少同频干扰。
    
- **频率复用记号 N × S × K**
    
    - N = 簇大小
        
    - S = 每 cell 扇区数
        
    - K = 每 cell 分配信道数
        
- 分数频率复用 (FFR)：边缘区与中心区使用不同频率，减轻边界干扰。
    

---

### 3️⃣ Handoff（切换）

- 当用户移出当前 cell 范围，需切换到新的 BS。
    
- 保留 “guard channels” 专门用于正在进行的通话。
    
- “ping-pong effect” 出现在边界信号强度相似时。
    

---

### 4️⃣ GSM 体系

- **接入方式：TDMA**（时分多址）
    
- 频段：上行 890–915 MHz，下行 935–960 MHz （各 25 MHz）
    
- 每 200 kHz → 1 信道 → 8 时隙（≈ 33.85 kbps 每用户）。
    
- 一帧 = 26 时隙（24 业务 + 2 控制/空闲），周期 120 ms。
    
- **架构组件：**
    
    - ME + SIM
        
    - BTS + BSC （组成 BSS）
        
    - MSC + HLR + VLR + AuC + EIR （核心网）
        

---

### 5️⃣ LTE 基础

- **OFDMA（下行）+ SC-FDMA（上行）**
    
- **Frame 结构：**
    
    - 超帧 = 10 ms （循环）
        
    - 每 超帧 = 10 个 subframes （1 ms ）
        
    - 每 subframe = 2 slot （各 0.5 ms ），上下行各一。
        
- **Resource Block (RB)** = 12 subcarriers × 1 slot (0.5 ms)。
    
    - 每 subcarrier = 15 kHz → RB 带宽 180 kHz。
        
    - 每 slot 6–7 symbols （取决于 cyclic prefix）。
        
    - **Normal CP：** 4.7–5.2 μs（7 symbols）
        
    - **Extended CP：** 16.7 μs（6 symbols）。
        
- **示例结果：**
    
    - Normal CP → 每 RB 84 resource elements（12×7）
        
    - 20 MHz = 100 RB → 1200 subcarriers。
        
    - 64-QAM (6 bit/sym) → 峰值速率 ≈ 100.8 Mbps （不含 MIMO）。
        

---

### 6️⃣ 代际演进速览

|代|特征|典型制式|
|---|---|---|
|1G|模拟语音 FDMA|AMPS, TACS|
|2G|数字语音 TDMA|GSM, D-AMPS|
|2.5G|语音+数据|GPRS, EDGE|
|3G|高速语音+数据 CDMA|WCDMA, CDMA2000|
|3.5G|增强 HSPA||
|4G|全 IP 高速 OFDMA|LTE|
|5G|超高速+低时延+海量连接|NR|

### ✅ 一、章节知识结构概览

**1️⃣ Key 5G Targets（核心目标）**

- **Data Rate**：5G = 20 Gbps （4G 仅 1 Gbps）
    
- **Latency**：从 30 ms → 1 ms
    
- **Connection Density**：每 km² 支持 1 million devices（4G 仅 100 k）
    

**2️⃣ New Applications**

- **Enhanced Broadband**：家庭无线宽带、4K/VR 等
    
- **Ultra-reliable Low Latency**：自动驾驶、工业控制、远程手术
    
- **Massive M2M/IoT**：海量设备连接
    

**3️⃣ 5G Technologies**

- 提高 **bps/Hz（频谱效率）**
    
- 减小 **Cell Radius → 提高 Reuse**
    
- 使用 **New Spectrum**（尤其 mmWave）
    

**4️⃣ NOMA（Non-Orthogonal Multiple Access）**

- 利用**功率**作为第四个复用维度
    
- 多用户信号叠加后通过 **SIC（Successive Interference Cancellation）** 解码
    
- 近用户先解高功率信号，远用户解码难度更高
    

**5️⃣ Full-Duplex Wireless**

- 在同一频率同时发/收（减少时延）
    
- 问题：自干扰 → 需 “Attenuation + Delay” 电路抵消
    

**6️⃣ Massive MIMO & 3D Beamforming**

- 超百阵元 + 垂直/水平波束赋形（elevation + azimuth）
    
- 服务高层建筑和无人机用户
    

**7️⃣ MEC (Mobile Edge Computing)**

- 微云部署在基站附近，减少传输时延
    
- 支持 AI、AR/VR、语音识别 等计算密集型任务
    

**8️⃣ New Spectrum**

- 使用 6–100 GHz 高频段（尤其 26/28 GHz mmWave）
    
- 高频带宽 ↑ → 容量 ↑，但 传输距离 ↓，需更多基站
    

**9️⃣ Summary & Quiz**

- 5G = 超高速 + 超低时延 + 海量连接
    
- NOMA → 共享频谱多用户接入
    
- Full-Duplex → 双向同时通信
    
- Massive MIMO → 3D 波束覆盖
    
- MEC → 边缘计算低延迟
    
- New Spectrum → mmWave 频段

# chapter 10

## Chapter 10 结构总览

**主题：** Bluetooth（蓝牙）作为短距离无线通信技术  
**主线：**

1. 历史、版本、市场
    
2. 蓝牙经典（Classic Bluetooth）
    
3. 蓝牙低功耗（BLE）
    
4. 关键技术机制（跳频、调制、连接、功耗等）
    

---

## 🧩 一、Bluetooth History & Market

- 1994 由 Ericsson 发起，1998 Intel、IBM、Nokia、Toshiba 等成立 Bluetooth SIG。
    
- 名称来自丹麦国王 Harald Blåtand （意为“蓝牙”）。
    
- IEEE 802.15.1 标准（2002 年发布）。
    
- 特点：**低功耗、低成本、小型化**。
    
- 应用场景：耳机、可穿戴、工业传感、智能家居。
    
- 2021 年预测 48 亿设备使用蓝牙（增长率 8% CAGR）。
    

---

## 🧩 二、Bluetooth Versions（表 10.1）

|版本|年份|特性|
|---|---|---|
|1.1|2002|IEEE 802.15.1 标准化|
|1.2|2003|自适应跳频 AFH 避免干扰|
|2.0 + EDR|2004|2–3 Mbps，降低占空比|
|4.0|2010|BLE （低功耗，蓝牙智能）|
|5.0|2016|更远距离、更快速率|
|5.3|2021|高/低占空切换、广告效率提升|

---

## 🧩 三、Bluetooth Classic 核心

### 📡 网络结构：Piconet & Scatternet

- **Piconet：** 1 个 master + 最多 7 个 active slave + 255 个 parked slave。
    
- **Scatternet：** 多个 piconet 互联（节点可在一个 active 、一个 park 状态）。
    
- 通信距离 ≈ 10 m。
    

### ⚙️ Spectrum & Channels

- ISM 频段 2.4 GHz （2402 – 2480 MHz，79 个 1 MHz 信道）。
    

### 📈 Modulation & Rates

- **BR：** GFSK ，1 Mbps
    
- **EDR：** π/4 DQPSK （2 Mbps），8DPSK （3 Mbps）
    

### 🔁 Frequency Hopping

- 625 μs 时隙（3200 Hz 时钟）
    
- 每包 1、3、5 slot（偶数槽给 master，奇数槽给 slave）
    
- 跳频率 320 – 1600 Hz
    
- 目的：**避免干扰、提高安全性**
    

### 🧱 Packet & Address

- 包 = Access Code (68–72b) + Header (54b) + Payload (0–2745b)。
    
- MAC = 48 位（LAP + UAP + NAP）。
    

### 🎯 AFH （Adaptive Frequency Hopping）

- 识别 Wi-Fi 干扰信道 → 只在 “好信道” 间跳。
    
- 79 个信道中最少保留 20 个 用于跳频。
    

---

## 🧩 四、Bluetooth States & Connection

**8 个状态 → 4 大类：**

- **Disconnected：** Standby
    
- **Connecting：** Inquiry → Page
    
- **Active：** Connected、Transmit
    
- **Low Power：** Hold、Sniff、Park  
    （见 Fig. 17）
    

**连接建立过程（Fig. 18）：**

- Master 广播 Inquiry → Slave 响应 → Page & Page Response → FHS 同步 → ACK/POLL → 建立连接。
    
- 跳频子集 32 个信道 → 分 2 个 16-channel train 交替。
    
- 一次 Inquiry 最大 10.24 s。
    

---

## 🧩 五、Protocol Stack （Fig. 19）

|层级|主要协议 / 功能|
|---|---|
|RF|GFSK 跳频调制|
|Baseband|TDD 半双工 + 时隙管理|
|L2CAP|多路复用、分段重组、QoS 控制|
|Middleware|Audio、Link Manager|
|Application|Profiles （HSP、HFP、A2DP、HID 等）|

常见 Profiles （表 10.2）：

- **HSP** 耳机
    
- **HFP** 免提
    
- **A2DP** 音频流
    
- **HID** 键鼠、手柄
    
- **AVRCP** 遥控
    
- **FTP** 文件传输
    

---

## 🧩 六、Bluetooth Low Energy (BLE / Bluetooth 4.0)

### 目标 IoT 场景（小功耗、小数据量）

**特点：**

- 功耗仅 1–50 % of Classic
    
- 星形拓扑 （不需 Scatternet）
    
- 低成本、小数据、广播式通信
    

### Channel & Frequency

- 40 个信道（每个 2 MHz 宽）
    
    - 37 个 Data + 3 个 Advertising (37, 38, 39)
        
- 避开 Wi-Fi 信道 1, 6, 11。
    

### Modulation & Rate

- 二进制 GFSK ，1 Mbps。
    

### Hopping & Connection Interval

- 设备周期性 Wake up → 连接事件 → Sleep。
    
- 跳频由主设备决定，支持 7.5 ms ~ 4 s 间隔。
    

---

✅ **总结关键词速记：**

> 2.4 GHz ISM — 79 channels (1 MHz) Classic / 40 channels (2 MHz) BLE  
> FHSS (625 μs slot → 320–1600 Hz hop)  
> BR 1 Mbps / EDR 2–3 Mbps / BLE 1 Mbps  
> 7 active + 255 parked slaves per piconet  
> AFH 避 Wi-Fi 干扰 (≥ 20 good channels)  
> 连接状态 = Inquiry → Page → Connected  
> Profiles = HSP / HFP / A2DP / HID / FTP  
> BLE = 低功耗 IoT ，简化 40 信道 结构

