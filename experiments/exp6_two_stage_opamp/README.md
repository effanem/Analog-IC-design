# Experiment 5 — Two-Stage Miller-Compensated CMOS Op-Amp

**Course:** MAVLD504 — Analog IC Design Lab  
**Tool:** Cadence Virtuoso | **Process:** UMC 180 nm CMOS  
**Author:** Syed Faheem (25MVD0030)

---

## Objective

To design and analyze a two-stage CMOS operational amplifier that achieves high gain, wide bandwidth, and stable operation.

---

## Tools Required

- Cadence Virtuoso | UMC 180 nm CMOS

---

## Introduction

A single differential stage cannot simultaneously provide high gain and low output impedance to drive a load. The two-stage CMOS op-amp solves this by cascading a differential amplifier (Stage 1) with a common-source amplifier (Stage 2). A Miller compensation capacitor C_c between the two stages ensures frequency stability by deliberately splitting the two poles far apart.

---

## Architecture

### Stage 1 — Differential Amplifier with Active Load

M1 and M2 form the NMOS differential input pair. M3 and M4 are PMOS current mirror active loads. M5 (tail current source) provides constant bias I_tail.

$$A_{v1} = g_{m1}(r_{o2} \| r_{o4})$$

### Stage 2 — Common-Source Amplifier

M6 is a common-source NMOS amplifier. M7 is the active NMOS load.

$$A_{v2} = g_{m6}(r_{o6} \| r_{o7})$$

### Total Open-Loop Gain

$$A_v = A_{v1} \times A_{v2} = g_{m1}(r_{o2} \| r_{o4}) \times g_{m6}(r_{o6} \| r_{o7})$$

### Miller Compensation

C_c connects from the output of Stage 2 back to the input of Stage 2. This introduces a dominant low-frequency pole and pushes the non-dominant pole to higher frequencies.

$$p_1 \approx \frac{1}{R_1 C_c(A_{v2}+1)}, \quad p_2 \approx \frac{1}{R_2 C_L}$$

A nulling resistor R_z converts the RHP zero (from feedforward through C_c) into an LHP zero, further improving phase margin.

---

## Circuit Diagram

### Topology Reference

![Two-Stage CMOS Op-Amp Topology](images/page_06_img1.png)

### Full Schematic in Cadence

![Schematic in Cadence Virtuoso](images/page_06_img2.png)

---

## Specifications

| Parameter | Target |
|-----------|--------|
| DC Gain | 60 dB (≈ 1000 V/V) |
| Gain-Bandwidth Product | 30 MHz |
| Phase Margin | ≥ 60° |
| Slew Rate | 20 V/µs |
| Load Capacitance C_L | 2 pF |
| ICMR | 0.8 V – 1.6 V |
| Power | 300 µW |
| µ_n C_ox | 258 µA/V² |
| µ_p C_ox | 94 µA/V² |
| V_th,n | 0.3 V |
| V_th,p | 0.45 V |

---

## Design Procedure

### 1. Compensation Capacitor

$$C_c \approx 0.22 \times C_L = 0.22 \times 2\,pF = 0.44\,pF \rightarrow \text{use } 0.75\,pF$$

### 2. Tail Current from Slew Rate

$$I_5 = SR \times C_c = 20\,V/\mu s \times 0.75\,pF = 15\,\mu A \rightarrow \text{use } 16\,\mu A$$

### 3. First Stage Transconductance

$$g_{m1} = GBW \times 2\pi C_c = 30\,MHz \times 2\pi \times 0.75\,pF \approx 141\,\mu S$$

### 4. Sizing M1, M2 (NMOS input pair)

$$\left(\frac{W}{L}\right)_{1,2} = \frac{g_{m1}^2}{2 I_{D1} \mu_n C_{ox}} = \frac{(141\,\mu S)^2}{2 \times 8\,\mu A \times 258\,\mu A/V^2} \approx 5.52$$

### 5. Sizing M3, M4 (PMOS active load) from ICMR_max

$$V_{SG3} = V_{DD} - V_{ICMR_{max}} + V_{th,n} \leq 0.5\,V$$

$$\left(\frac{W}{L}\right)_{3,4} = \frac{2 \times 8\,\mu A}{94\,\mu A/V^2 \times (0.5 - 0.45)^2} \approx 68$$

### 6. Sizing M6 (NMOS second stage)

$$g_{m6} \geq 10 \times g_{m1} \implies g_{m6} = 10 \times 141\,\mu S = 1.41\,mS$$

With I_D6 = 16 µA:

$$\left(\frac{W}{L}\right)_6 = \frac{g_{m6}^2}{2 I_{D6} \mu_p C_{ox}} = \frac{(1510\,\mu S)^2}{2 \times 16\,\mu A \times 94\,\mu A/V^2} \approx 320.88 \rightarrow \text{tuned to } 29.32$$

### 7. Sizing M7 (NMOS bias mirror)

$$\left(\frac{W}{L}\right)_7 \approx 0.81 \rightarrow \text{tuned to } 3.28$$

### 8. Sizing M5 (tail current source)

With (V_GS5 − V_th,n) ≈ 0.6 V, I_D5 = 16 µA:

$$\left(\frac{W}{L}\right)_5 = \frac{2 \times 16\,\mu A}{258\,\mu A/V^2 \times (0.6)^2} \approx 0.344$$

---

### Initial Design Table

| Transistor | Description | (W/L) initial |
|------------|-------------|---------------|
| M1, M2 | NMOS input pair | 5.52 |
| M3, M4 | PMOS active load | 68 |
| M5 | PMOS 2nd stage load | 0.344 |
| M6 | NMOS 2nd stage | 320.88 |
| M7 | NMOS bias mirror | 0.81 |

### Post-Iteration Final Values

After iterative tuning in Cadence to reduce gain from ~3000 V/V down to ~1000 V/V while preserving phase margin:

| Transistor | Role | Final W/L (µm/µm) | Notes |
|------------|------|-------------------|-------|
| M1, M2 | NMOS input pair | 5.52 / 1 | Differential pair |
| M3, M4 | PMOS active load | 4 / 1 | Current mirror load |
| M5 | PMOS 2nd stage load | 68.32 / 1 | Output active load |
| M6 | NMOS 2nd stage | 29.32 / 1 | Common-source amplifier |
| M7 | NMOS bias (tail) | 3.28 / 1 | I_tail = 16 µA |
| C_c | Miller capacitor | 0.75 pF | Frequency compensation |
| R_z | Nulling resistor | 5 kΩ | Converts RHP → LHP zero |

---

## Observations

### Transient Response

Input (top) and output (bottom) waveforms. Large output swing relative to tiny input confirms high gain:

![Transient Response](images/page_09_img1.png)

### Peak-to-Peak Input Voltage

**Input peak-to-peak = 1.995 × 10⁻⁶ V ≈ 2 µV**

![Peak-to-Peak Input](images/page_09_img2.png)

### Peak-to-Peak Output Voltage

**Output peak-to-peak = 4.405 × 10⁻³ V ≈ 4.4 mV**

![Peak-to-Peak Output](images/page_10_img1.png)

Voltage gain ≈ 4.4 mV / 2 µV = **2200 V/V ≈ 66.9 dB** ✓

### Bode Plot

AC gain and phase vs frequency. Unity-gain frequency and phase at 0 dB marked:

![Bode Plot](images/page_10_img2.png)

### Pole-Zero Analysis

![Pole-Zero Analysis](images/page_11_img1.png)

### Noise Analysis

| Device | Param | Noise Contribution (V²/Hz) | % of Total |
|--------|-------|---------------------------|------------|
| M4 | fn | 1.00 × 10⁻⁴ | 45.15% |
| M3 | fn | 1.00 × 10⁻⁴ | 45.12% |
| M0 | fn | 7.72 × 10⁻⁶ | 3.31% |
| M1 | fn | 7.17 × 10⁻⁶ | 3.08% |
| M4 | id | 2.69 × 10⁻⁶ | 1.15% |

Total Summarized Noise = **2.33029 × 10⁻⁴ V²/Hz**  
Total Input-Referred Noise = **2.03971 × 10⁻⁹ V/√Hz = 2.04 nV/√Hz**

![Noise Summary](images/page_11_img2.png)

### Schematic with DC Operating Points

![DC Operating Points](images/page_12_img1.png)

---

## Transfer Function

From PZ analysis — dominant poles at f_p1 = −1.56 × 10⁴ Hz, f_p2 = −6.344 × 10⁷ Hz; dominant zero at f_z1 = −3.9964 × 10⁷ Hz; DC gain K = 1.11418 × 10³:

**Converting to rad/s:**

$$\omega_{p1} = 2\pi f_{p1} = -9.80 \times 10^4\,rad/s$$
$$\omega_{p2} = 2\pi f_{p2} = -3.986 \times 10^8\,rad/s$$
$$\omega_{z1} = 2\pi f_{z1} = -2.58 \times 10^8\,rad/s$$

$$H(s) = K \cdot \frac{\left(1 + \dfrac{s}{\omega_{z1}}\right)}{\left(1 + \dfrac{s}{\omega_{p1}}\right)\left(1 + \dfrac{s}{\omega_{p2}}\right)}$$

$$\boxed{H(s) = \frac{2210\left(1 + \dfrac{s}{2.51 \times 10^8}\right)}{\left(1 + \dfrac{s}{9.80 \times 10^4}\right)\left(1 + \dfrac{s}{3.986 \times 10^8}\right)}}$$

**Expanded polynomial form:**

$$H(s) = \frac{2210 + 8.80 \times 10^{-6}\,s}{1 + 1.02065 \times 10^{-5}\,s + 2.56 \times 10^{-14}\,s^2}$$

The zero at −40 MHz (from R_z) partially cancels the second pole at −63 MHz, delivering the observed healthy phase margin.

---

## Results

| Metric | Value |
|--------|-------|
| DC Gain A_v,dB | **66.96 dB (2221 V/V)** |
| f_3dB | **15.5596 kHz** |
| Unity-Gain Frequency f_0dB | **45.9888 MHz** |
| Phase Margin | **69.93°** |
| Input-Referred Noise | **2.04 nV/√Hz** |
| Tail Current I_5 | 16 µA |

## Inference

The two-stage CMOS op-amp successfully meets all performance targets. Miller compensation with the nulling resistor stabilizes the two-stage structure by converting the RHP zero to a beneficial LHP zero. Iterative transistor sizing was required to bring gain from ~3000 V/V down to the target ~1000 V/V while maintaining phase margin above 60°. The PMOS active loads (M3, M4) dominate the noise — increasing g_m1 of the input pair is the most effective path to reducing input-referred noise.
