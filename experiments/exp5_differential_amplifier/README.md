# Experiment 4 — Current Mirror-Load Differential Amplifier

**Course:** MAVLD504 — Analog IC Design Lab  
**Tool:** Cadence Virtuoso | **Process:** UMC 180 nm CMOS  
**Author:** Syed Faheem (25MVD0030)

---

## Aim

To design a current mirror-load differential amplifier with the following specifications:

| Specification | Target |
|---------------|--------|
| Gain A_v | 100 V/V |
| Unity Gain Bandwidth (UGB) | 5 MHz |
| Slew Rate (SR) | 5 V/µs |
| ICMR_max | 1.6 V |
| ICMR_min | 0.8 V |
| Power Consumption | ≤ 0.3 mW |
| Load Capacitance C_L | 10 pF |

---

## Tools Required

- Cadence Virtuoso | UMC 180 nm CMOS

---

## Introduction

A differential amplifier amplifies the difference between two input signals while rejecting signals common to both inputs (common-mode rejection). When implemented with a current-mirror active load (M3, M4), the circuit achieves high differential gain and excellent CMRR. M3 is diode-connected — it senses the drain current of M1 and forces M4 to source an identical current, combining both half-circuit contributions at the output.

**Small-signal currents in the differential pair:**

$$i_{d1} = \frac{I_{SS}}{2} + g_m\frac{v_{id}}{2}, \quad i_{d2} = \frac{I_{SS}}{2} - g_m\frac{v_{id}}{2}$$

**Differential voltage gain:**

$$A_v = \frac{v_{od}}{v_{id}} \approx g_{m2}(r_{o2} \| r_{o4})$$

**CMRR:**

$$CMRR = \frac{A_d}{A_{cm}}$$

---

## Circuit Diagram

![Current Source Differential Amplifier](images/page_02_img1.png)

![Amplifier with ICMR and Bias Labels](images/page_02_img2.png)

---

## Design Procedure

### Step 1 — Tail Current from Slew Rate

When a large differential step is applied, all of I_SS charges C_L:

$$SR = \frac{dV_{out}}{dt} = \frac{I_{SS}}{C_L}$$

$$I_{SS} = SR \times C_L = 5\,V/\mu s \times 10\,pF = \mathbf{50\,\mu A}$$

Each half carries **I_D = 25 µA**.

---

### Step 2 — PMOS Load Sizing from ICMR_max

The maximum input common-mode voltage limits V_SG of M3/M4:

$$V_{GS3} = V_{DD} - V_{ICMR_{max}} + V_{TH1} = 1.8 - 1.6 + 0.3 = 0.5\,V$$

Using PMOS square law with µ_p C_ox = 94 µA/V², I_DS = 25 µA per side:

$$\left(\frac{W}{L}\right)_{3,4} = \frac{2 \times I_{DS}}{\mu_p C_{ox}(V_{GS3} - |V_{THP}|)^2} = \frac{2 \times 25\,\mu A}{94\,\mu A/V^2 \times (0.5 - 0.45)^2} \approx 212.76$$

Taking L = 1 µm: **W₃,₄ = 212.76 µm**

---

### Step 3 — NMOS Input Pair from UGB

$$g_{m1,2} = UGB \times 2\pi C_L = 5\,MHz \times 2\pi \times 10\,pF \approx 314.15\,\mu S$$

Using NMOS square law with µ_n C_ox = 258 µA/V²:

$$W_{1,2} = \frac{g_{m1,2}^2}{2\mu_n C_{ox} I_D} = \frac{(314.15 \times 10^{-6})^2}{2 \times 258 \times 10^{-6} \times 25 \times 10^{-6}} \approx 7.65\,\mu m$$

---

### Step 4 — Tail Current Source from ICMR_min

$$V_{ICMR(MIN)} = V_{GS1} + V_{DSat(M0)}$$

$$V_{DSat(M0)} = 0.8 - \sqrt{\frac{2I_{D,M1}}{\mu_n C_{ox}(W/L)_1}} - V_{th1} = 0.8 - \sqrt{\frac{50\,\mu A}{258\,\mu A/V^2 \times 7.65}} - 0.3 \approx 0.34\,V$$

$$I_{D(M0)} = \frac{1}{2}\mu_p C_{ox}\left(\frac{W}{L}\right)_{M0}(V_{GS(M0)} - |V_{TH}|)^2$$

$$\frac{W}{L(1\,\mu m)} = \frac{2 \times 50\,\mu A}{258\,\mu A/V^2 \times (0.34)^2} \implies W_{M0} = 3.34\,\mu m$$

---

### Frequency Analysis — Poles and Zeros

![Frequency Analysis Poles and Zeros Diagram](images/page_05_img1.png)

$$Fp_1 = \frac{1}{2\pi R_{out} C_L} \quad \text{(dominant output pole)}$$

$$Fp_2 = \frac{g_{m3}}{2\pi C_m} \quad \text{(mirror pole)}$$

$$Fz = \frac{2g_{m3}}{2\pi C_m} \quad \text{(mirror zero)}$$

---

### Final Transistor Widths

| Transistor | Role | Width |
|------------|------|-------|
| M0 | Tail current source (PMOS) | **3.34 µm** |
| M1 | NMOS input (−) | **7.65 µm** |
| M2 | NMOS input (+) | **7.65 µm** |
| M3 | PMOS current mirror (diode) | **212.76 µm** |
| M4 | PMOS current mirror (load) | **212.76 µm** |

All transistors: L = 1 µm

---

## Small Signal Analysis

![Small Signal Equivalent Circuit](images/page_07_img1.png)

Assuming (1/g_m3) << r_o1, r_o3:

$$V_{G3} \approx -\frac{g_{m1}}{g_{m3}} \cdot \frac{V_{id}}{2}$$

$$i_o = -g_{m4}V_{G3} + g_{m2}\frac{V_{id}}{2} = \frac{V_{id}}{2}\left(\frac{g_{m1}g_{m4}}{g_{m3}} + g_{m2}\right)$$

$$V_{out} = -(r_{o2} \| r_{o4}) \cdot i_o$$

$$V_{out} = -(r_{o2} \| r_{o4}) \cdot \frac{V_{id}}{2}\left(\frac{g_{m1}g_{m4}}{g_{m3}} + g_{m2}\right)$$

---

## Circuit Schematic

![Circuit Schematic](images/page_07_img2.png)

![Schematic Detail](images/page_07_img3.png)

![Schematic Detail 2](images/page_07_img4.png)

![Schematic Detail 3](images/page_07_img5.png)

![Schematic Detail 4](images/page_07_img6.png)

![Schematic Detail 5](images/page_07_img7.png)

![Schematic Detail 6](images/page_07_img8.png)

---

## Observations

### Noise Summary

| Device | Param | Noise Contribution (V²/Hz) | % of Total |
|--------|-------|---------------------------|------------|
| M0 (tail) | id | 2.31394 × 10⁻⁸ | 0.98% |
| M1 (input) | fn | 1.13424 × 10⁻⁶ | 48.09% |
| M2 (input) | fn | 1.13389 × 10⁻⁶ | 48.08% |

Total Summarized Noise = **2.35849 × 10⁻⁶ V²/Hz**  
Total Input-Referred Noise = **2.24239 × 10⁻⁹ V/√Hz = 2.24 nV/√Hz**

![Noise Summary](images/page_08_img1.png)

### Output Noise vs Frequency Plot

![Output Noise Plot](images/page_08_img2.png)

---

### Magnitude-Phase (Bode) Plot

![Bode Plot](images/page_09_img1.png)

---

### Transient Response

![Transient Response](images/page_09_img2.png)

---

### Peak-to-Peak Measurement

Peak-to-peak output = **2.000 × 10⁻³ V = 2 mV**

![Peak-to-Peak](images/page_10_img1.png)

---

### Pole-Zero Analysis

![Pole-Zero Analysis](images/page_10_img2.png)

---

### Schematic with DC Operating Points

![DC Operating Points](images/page_10_img3.png)

---

## Calculations

$$H(S) = \frac{k\left(1 + \dfrac{S}{\omega_Z}\right)}{\left(1 + \dfrac{S}{\omega_{P1}}\right)\left(1 + \dfrac{S}{\omega_{P2}}\right)}$$

**k = 40.88 dB = 110.66 V/V** (DC gain)

| Pole / Zero | Frequency | ω (rad/s) |
|-------------|-----------|-----------|
| Dominant pole p1 | −7.87 × 10⁴ Hz | −49.44 × 10⁴ rad/s |
| Second pole p2 | −3.35 × 10⁷ Hz | −20.98 × 10⁷ rad/s |
| Zero z1 | −6.89 × 10⁷ Hz | −43.16 × 10⁷ rad/s |

$$\therefore H(S) = \frac{110.66\left(\dfrac{s}{43.16 \times 10^7} + 1\right)}{\left(\dfrac{s}{49.44 \times 10^4} + 1\right)\left(\dfrac{s}{20.98 \times 10^7} + 1\right)}$$

---

### Root Locus Plot

All closed-loop poles remain strictly in the Left-Half Plane for all positive gain values — the system is absolutely stable.

![Root Locus Plot](images/page_11_img1.png)

---

## Results

| Metric | Value |
|--------|-------|
| Phase Margin | **84.02°** |
| Unity-Gain Frequency f_0dB | **8.97 MHz** |
| −3 dB Bandwidth f_3dB | **59.98 kHz** |
| Midband Gain | **40.88 dB (110.66 V/V)** |
| DC Gain | 55.38 V/V |
| Input-Referred Noise | **2.24 nV/√Hz** |

## Inference

The differential amplifier with current mirror load achieves excellent stability with a phase margin of 84.02° and a high midband gain of 110.66 V/V (40.88 dB). The large dominant pole at 59.98 kHz successfully compensates the circuit while delivering unity-gain bandwidth up to 8.97 MHz. The input pair (M1, M2) dominates the noise at 48% each — increasing g_m of the input pair is the primary lever to reduce input-referred noise. The root locus confirms unconditional stability for all positive gain values.
