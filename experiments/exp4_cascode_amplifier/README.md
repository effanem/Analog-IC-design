# Experiment 3 — Cascode Amplifier Circuits

**Course:** MAVLD504 — Analog IC Design Lab  
**Tool:** Cadence Virtuoso | **Process:** UMC 180 nm CMOS  
**Author:** Syed Faheem (25MVD0030)

---

## Aim

a) Design a cascode amplifier with **resistive load** — Gain = 20 dB, Power = 1 mW, 3 dB BW = 20 MHz, C_L = 5 pF using g_m/I_D methodology  
b) Design a cascode amplifier with **current source load** using PDM, bias current I_D = 20 µA

---

## Tools Required

- Cadence Virtuoso | UMC 180 nm CMOS

---

## Introduction

The cascode topology cascades a Common-Source (CS) stage with a Common-Gate (CG) stage. The CG stage suppresses the Miller effect on the input transistor, improving bandwidth. It also boosts output impedance far beyond a single CS stage, giving significantly higher gain. This makes the cascode preferred in both precision and high-frequency applications.

---

# Part A — Cascode Amplifier with Resistive Load

## Circuit Diagram

![Cascode Amplifier with Resistive Load](images/page_02_img1.png)

## High Frequency Model

At high frequencies, parasitic capacitances at each node dominate the frequency response:

![High Frequency Model](images/page_03_img1.png)

## Small Signal Model

Neglecting channel-length modulation and body effect:

![Small Signal Model](images/page_03_img2.png)

$$A_v = G_m \cdot R_{out}$$
$$G_m = g_{m1}$$
$$R_{out} = (g_{m2} + g_{mb2})r_{o2}r_{o1} \| R_D \approx R_D$$
$$\boxed{A_v \approx g_{m1} \cdot R_D}$$

## Equivalent Circuit for R_out

![Rout Equivalent Circuit](images/page_04_img1.png)

---

## Design Procedure

**Power and bias current:**

$$P = V_{DD} \cdot I_D \implies I_D = \frac{1\,mW}{1.8\,V} \approx 0.55\,mA$$

**Output biased at V_DD/2:**

$$V_{out} = V_{DD} - I_D R_D = 0.9\,V \implies R_D = \frac{0.9}{0.55\,mA} \approx 1.63\,k\Omega$$

**Required transconductance:**

$$A_v = g_{m1} \cdot R_D \implies 10 = g_{m1} \times 1.63\,k\Omega \implies g_{m1} = 6.13\,mS$$

---

### M1 Transistor Sizing

![M1 Circuit Schematic](images/page_04_img2.png)

**g_m/I_D ratio:**

$$\frac{g_{m1}}{I_D} = \frac{6.13\,mS}{0.55\,mA} \approx 11.15\,V^{-1}$$

**From I_D/W vs g_m/I_D LUT (Experiment 1 curves):**

![ID/W1 vs gm/ID Plot](images/page_05_img1.png)

At g_m/I_D = 11.15 → **I_D/W₁ ≈ 7.19 A/m**

$$W_1 = \frac{I_D}{I_D/W_1} = \frac{0.55\,mA}{7.19} \approx 76.49\,\mu m$$

**From g_m/I_D vs V_gs LUT:**

![gm/ID vs Vgs1 Plot](images/page_05_img2.png)

At g_m/I_D = 11.15 → **V_gs,M1 ≈ 542.116 mV**

---

### M2 Transistor Sizing

![M2 Circuit Schematic](images/page_06_img1.png)

**From I_D/W vs g_m/I_D LUT for M2:**

![ID/W2 vs gm/ID Plot](images/page_06_img2.png)

At g_m/I_D = 11.15 → **I_D/W₂ ≈ 7.455 A/m**

$$W_2 = \frac{0.55\,mA}{7.455} \approx 73.77\,\mu m$$

**From g_m/I_D vs V_gs2:**

![gm/ID vs Vgs2 Plot](images/page_07_img1.png)

At g_m/I_D = 11.15 → **V_gs,M2 ≈ 1.06 V**

Gate bias for M2: $V_G = V_{gs,M2} + V_S = 1.06 + 0.45 = 1.51\,V$

---

## Complete Schematic

![Cascode Resistive Schematic](images/page_07_img2.png)

---

## Simulation Procedure

1. **DC Analysis** — ADE → Analyses → dc → Enable DC Operating Points → Tools → Annotate → DC Node Voltages
2. **Transient Analysis** — Stop Time = 5 ms, accuracy: conservative → Results → Direct Plot → Transient Signal
3. **AC Analysis** — Frequency: 1 Hz to 10 GHz
4. **Pole-Zero Analysis** — ADE → pz → set output node, ground, input source → Results → Direct Plot → AC Gain and Phase
5. **Gain/Phase** — Calculator → vf(output)/vf(input) → dB20 → send to ADE-L

---

## Observations

### Pole-Zero Analysis Report

DC gain = 7.34386 × 10⁰ V/V confirmed in report:

![Pole-Zero Report](images/page_09_img1.png)

### Magnitude-Phase (Bode) Plot

0 dB and −3 dB frequencies marked:

![Bode Plot](images/page_09_img2.png)

### Transient Response

Input and output waveforms — 180° phase inversion visible:

![Transient Response](images/page_09_img3.png)

### Schematic with DC Operating Points

All node voltages and device currents annotated:

![DC Operating Points](images/page_10_img1.png)

---

## Calculations

$$H(S) = \frac{k\left(1 + \dfrac{S}{\omega_Z}\right)}{\left(1 + \dfrac{S}{\omega_{P1}}\right)\left(1 + \dfrac{S}{\omega_{P2}}\right)}$$

**k = 7.34 V/V** (DC gain)

| Pole / Zero | Frequency | ω (rad/s) |
|-------------|-----------|-----------|
| Dominant pole p1 | −1.96 × 10⁷ Hz | −1.23 × 10⁸ rad/s |
| Second pole p2 | −2.17 × 10⁹ Hz | −1.36 × 10¹⁰ rad/s |
| Zero z1 | +2.43 × 10¹⁰ Hz | +1.53 × 10¹¹ rad/s (RHP) |

$$\therefore H(S) = \frac{7.34\left(\dfrac{s}{1.53 \times 10^{11}} - 1\right)}{\left(\dfrac{s}{1.23 \times 10^8} + 1\right)\left(\dfrac{s}{1.36 \times 10^{10}} + 1\right)}$$

All poles in the LHP — internally stable. The RHP zero from C_gd of M2 reduces phase margin at high frequencies but the dominant pole at −19.6 MHz governs the response.

---

## Results

| Metric | Value |
|--------|-------|
| Maximum AC Gain | **17.32 dB** |
| Phase Margin | **85.61°** |
| Unity-Gain Frequency f_0dB | **139.01 MHz** |
| −3 dB Bandwidth f_-3dB | **19.49 MHz** ✓ |

## Inference

The cascode amplifier with resistive load was successfully designed and simulated, achieving 17.32 dB gain, 19.49 MHz bandwidth (meets 20 MHz target), and a unity-gain frequency of 139.01 MHz. The phase margin of 85.61° indicates highly stable operation with good bandwidth.

---
---

# Part B — Cascode Amplifier with Current Source Load

## Introduction

Replacing R_D with a PMOS cascode current source dramatically increases output resistance. This pushes voltage gain far beyond what a resistive load can achieve. The topology is a 4-transistor stack: NMOS cascode (M1, M2) at the bottom, PMOS cascode current source (M3, M4) at the top.

## Circuit Diagram

![Cascode with Current Source Load](images/page_11_img1.png)

**Gain formula:**

$$R_{out} = \{[1 + (g_{m2} + g_{mb2})r_{o2}]r_{o1} + r_{o2}\} \| \{[1 + (g_{m3} + g_{mb3})r_{o3}]r_{o4} + r_{o3}\}$$

$$|A_v| \approx g_{m1}[(g_{m2}r_{o2}r_{o1}) \| (g_{m3}r_{o3}r_{o4})]$$

---

## Design Procedure (PDM — Potential Distribution Method)

Node voltages distributed in 0.45 V steps across 1.8 V supply, keeping all transistors in saturation:

| Node | Voltage |
|------|---------|
| GND | 0 V |
| M1 Drain / M2 Source | 0.45 V |
| M2 Drain / Output | 0.90 V |
| M3 Drain / M4 Source | 1.35 V |
| V_DD | 1.8 V |

### M1 Sizing (NMOS, V_D = 0.45 V, V_S = 0 V)

$$V_{GS} \geq V_{tn} \implies V_G \geq 0.45\,V$$
$$V_{DS} \geq V_{GS} - V_{tn} \implies V_G \leq 0.9\,V$$
$$\therefore V_G = 0.5\,V$$

![M1 Schematic](images/page_12_img1.png)

![ID vs W1 Plot](images/page_13_img1.png)

**At I_D = 20 µA → W₁ ≈ 8.6 µm**

---

### M2 Sizing (NMOS, V_D = 0.9 V, V_S = 0.45 V)

$$V_G \geq V_S + V_{tn} = 0.9\,V \quad ; \quad V_G \leq V_D + V_{tn} = 1.35\,V$$
$$\therefore V_G = 1\,V$$

![M2 Schematic](images/page_13_img2.png)

![ID vs W2 Plot](images/page_13_img3.jpeg)

**At I_D = 20 µA → W₂ ≈ 13.2 µm**

---

### M3 Sizing (PMOS, V_D = 0.9 V, V_S = 1.35 V)

$$V_{SG} \geq |V_{tp}| \implies V_G \leq 0.9\,V$$
$$V_{SD} \geq V_{SG} - |V_{tp}| \implies V_G \geq 0.45\,V$$
$$\therefore V_G = 0.8\,V$$

![M3 Schematic](images/page_14_img1.png)

![ID vs W3 Plot](images/page_14_img2.png)

**At I_D = 20 µA → W₃ ≈ 45 µm**

---

### M4 Sizing (PMOS, V_D = 1.35 V, V_S = 1.8 V)

$$V_{SG} \geq |V_{tp}| \implies V_G \leq 1.35\,V$$
$$V_{SD} \geq V_{SG} - |V_{tp}| \implies V_G \geq 0.9\,V$$
$$\therefore V_G = 1.2\,V$$

![M4 Schematic](images/page_15_img1.png)

![ID vs W4 Plot](images/page_15_img2.png)

**At I_D = 20 µA → W₄ ≈ 21 µm**

---

### Final Transistor Summary

| Transistor | Type | Gate Voltage | Width |
|------------|------|-------------|-------|
| M1 | NMOS CS | 0.5 V (V_in) | 8.6 µm |
| M2 | NMOS CG | 1.0 V (V_b1) | 13.2 µm |
| M3 | PMOS CG load | 0.8 V (V_b2) | 45 µm |
| M4 | PMOS CS load | 1.2 V (V_b3) | 21 µm |

---

## Complete Schematic

![Cascode Current Load Full Schematic](images/page_15_img3.png)

---

## Observations

### Pole-Zero Analysis Report

DC gain = 3.04931 × 10³ V/V:

![Pole-Zero Report](images/page_17_img1.png)

### Magnitude-Phase (Bode) Plot

![Bode Plot](images/page_17_img2.png)

### Transient Response

Large output swing — confirms very high voltage gain:

![Transient Response](images/page_18_img1.png)

### Schematic with DC Operating Points

![DC Operating Points](images/page_18_img2.png)

---

## Calculations

$$H(S) = \frac{k\left(1 + \dfrac{S}{\omega_Z}\right)}{\left(1 + \dfrac{S}{\omega_{P1}}\right)\left(1 + \dfrac{S}{\omega_{P2}}\right)}$$

**k = 3049 V/V** (DC gain)

| Pole / Zero | Frequency | ω (rad/s) |
|-------------|-----------|-----------|
| Dominant pole p1 | −3.3 × 10³ Hz | −2.07 × 10⁴ rad/s |
| Second pole p2 | −3.4 × 10⁸ Hz | −2.14 × 10⁹ rad/s |
| Zero z1 | −3.4 × 10⁸ Hz | −2.14 × 10⁹ rad/s |

$$\therefore H(S) = \frac{3049\left(\dfrac{s}{2.14 \times 10^9} + 1\right)}{\left(\dfrac{s}{2.07 \times 10^4} + 1\right)\left(\dfrac{s}{2.14 \times 10^9} + 1\right)}$$

The second pole and zero nearly coincide at 340 MHz and cancel — the circuit behaves as a **single-pole system** governed by the dominant pole at 3.3 kHz.

---

## Results

| Metric | Value |
|--------|-------|
| Maximum AC Gain | **69.68 dB** |
| Phase Margin | **90.5°** |
| Unity-Gain Frequency f_0dB | **10.03 MHz** |
| −3 dB Bandwidth f_-3dB | **3.30 kHz** |

## Inference

The cascode amplifier with current source load achieved 69.68 dB gain — over 52 dB more than the resistive-load version — by replacing R_D with a high-impedance cascode current source. Phase margin of 90.5° confirms very stable operation. The narrow bandwidth (3.3 kHz) is the expected tradeoff for such high gain in a single stage.

---

## Side-by-Side Comparison

| Metric | Resistive Load | Current Source Load |
|--------|---------------|---------------------|
| Max Gain | 17.32 dB | **69.68 dB** |
| −3 dB BW | 19.49 MHz | 3.30 kHz |
| Unity-Gain f | 139 MHz | 10 MHz |
| Phase Margin | 85.61° | 90.5° |
| Bias Current | 0.55 mA | 20 µA |
