# Experiment 6 — Fully Differential Telescopic Cascode Amplifier

**Course:** MAVLD504 — Analog IC Design Lab  
**Tool:** Cadence Virtuoso | **Process:** UMC 180 nm CMOS  
**Design Method:** Potential Distribution Method (PDM)  
**Author:** Syed Faheem (25MVD0030)

---

## Objective

Design a fully differential Telescopic Cascode Amplifier in UMC 180 nm CMOS using the Potential Distribution Method (PDM) for the following specifications:

| Specification | Value |
|---------------|-------|
| Voltage Gain A_v | 1000 V/V (60 dB) |
| Power Consumption | < 5 mW |
| Output Swing | 1.8 V |
| Load Capacitance C_L | 5 pF |
| Effective Channel Length | 0.5 µm |

---

## Tools Required

- Cadence Virtuoso | UMC 180 nm CMOS

---

## Introduction

The telescopic cascode amplifier achieves very high gain by stacking (cascoding) transistors, which significantly increases output resistance while suppressing channel-length modulation. Its differential input stage allows rejection of common-mode noise and higher input dynamic range. Although it sacrifices output voltage swing due to transistor stacking, it is favored in high-speed and low-power circuits because of its excellent gain-bandwidth product and power efficiency.

---

## Circuit Diagram

![Differential Telescopic Cascode Amplifier](images/page_02_img1.png)

---

## Functional Block Description

| Block | Transistors | Function |
|-------|------------|---------|
| Input Differential Pair | M1, M2 | Converts differential V_in to differential currents; primary g_m |
| NMOS Cascode | M3, M4 | Boosts output resistance; shields input devices from output swing |
| PMOS Cascode Load | M5, M6 | High-impedance active load |
| PMOS Current Mirror | M7, M8 | Enables differential-to-single-ended conversion at output |
| Bias Network | Mb1, Mb2, M9, I_REF1, I_REF2 | Stable DC operating points for all transistors |

---

## Working Principle

1. M1–M2 sense the differential input voltage (V_in+ − V_in−) and convert it to current variations
2. M3–M6 cascode devices isolate the input stage from output variations, boosting gain via increased R_out
3. M7–M8 current mirrors steer currents to the output node enabling differential-to-single-ended conversion
4. Bias circuitry (Mb1, Mb2, M9, I_REF1, I_REF2) generates stable operating points, keeping all transistors in saturation

---

## Design Procedure — PDM Node Voltage Budget

With V_DD = 1.8 V and required output swing = 1.8 V, each transistor needs V_DS_sat ≈ 0.3 V of headroom. Node voltages are distributed in 0.3 V steps:

| Node | Voltage | Transistors |
|------|---------|-------------|
| GND | 0 V | — |
| M9 Drain / M1,2 Source | 0.3 V | M9 tail |
| M1,2 Drain / M3,4 Source | 0.6 V | M1, M2 |
| M3,4 Drain / Output (X, Y) | 0.9 V | M3, M4 |
| M5,6 Drain | 1.35 V | M5, M6 |
| V_DD | 1.8 V | M7, M8 |

---

## Power Budget

$$I_{D,total} < \frac{5\,mW}{1.8\,V} = 2.77\,mA \implies I_{D,total} \approx 2.7\,mA$$

$$I_{REF2} = 0.2\,mA, \quad I_{REF1} \approx 0.5\,mA$$

---

## Transistor Sizing — Width Calculations

Each transistor is sized by simulating I_D vs W at the fixed PDM node voltages and reading off the width that delivers the required drain current.

---

### M9 — Tail Current Source (NMOS)

$$V_D = 0.3\,V, \quad V_S = 0\,V, \quad V_{tn} = 0.45\,V$$

Saturation conditions: $V_{GS} \geq V_{tn}; \quad V_{DS} \geq V_{GS} - V_{tn}$

$$V_G < 0.75\,V \implies \therefore V_G = 0.65\,V$$

**M9 Schematic:**

![M9 Schematic](images/page_04_img1.png)

**I_D vs W plot for M9:**

![ID vs W for M9](images/page_05_img1.png)

**At I_D = 2 mA → W₉ = 148.82 µm**

---

### M1, M2 — NMOS Input Differential Pair

$$V_D = 0.6\,V, \quad V_S = 0.3\,V, \quad V_{tn} = 0.45\,V$$

$$V_G < 1.05\,V \implies \therefore V_G = 0.9\,V$$

**M1, M2 Schematic:**

![M1 M2 Schematic](images/page_05_img2.png)

**I_D vs W plot for M1, M2:**

![ID vs W for M1 M2](images/page_06_img1.png)

**At I_D = 1 mA → W₁,₂ = 211.62 µm**

---

### M3, M4 — NMOS Cascode

$$V_D = 0.9\,V, \quad V_S = 0.6\,V, \quad V_{tn} = 0.45\,V$$

$$V_G < 1.35\,V \implies \therefore V_G = 1.25\,V$$

**M3, M4 Schematic:**

![M3 M4 Schematic](images/page_07_img1.png)

**I_D vs W plot for M3, M4:**

![ID vs W for M3 M4](images/page_07_img2.png)

**At I_D = 1 mA → W₃,₄ = 193.47 µm**

---

### M7, M8 — PMOS Current Mirror

$$V_D = 1.35\,V, \quad V_S = 1.8\,V, \quad |V_{tp}| = 0.45\,V$$

$$V_{SG} \geq |V_{tp}|; \quad V_{SD} \geq V_{SG} - |V_{tp}|$$

$$V_G > 0.9\,V \implies \therefore V_G = 1\,V$$

**M7, M8 Schematic:**

![M7 M8 Schematic](images/page_08_img1.png)

**I_S vs W plot for M7, M8:**

![IS vs W for M7 M8](images/page_08_img2.png)

**At I_D = 1 mA → W₇,₈ = 177.17 µm**

---

### Mb1 — NMOS Bias Mirror

$$I = I_{ref} \cdot \frac{(W/L)_2}{(W/L)_1}$$

For Mb1: $2\,mA = \frac{W_9}{W_{mb1}} \times 0.5\,mA$

$$W_{mb1} = \frac{W_9 \times 0.5\,mA}{2\,mA} = \frac{148.82 \times 0.5}{2} = 37.2\,\mu m$$

---

### Mb2 — PMOS Bias Mirror

For Mb2: $1\,mA = \frac{W_7}{W_{mb2}} \times 0.2\,mA$

$$W_{mb2} = \frac{W_7 \times 0.2\,mA}{1\,mA} = \frac{177.17 \times 0.2}{1} = 35.43\,\mu m$$

---

### Complete Transistor Summary

| Transistor | Gate Voltage | Width |
|------------|-------------|-------|
| M1, M2 | 0.9 V (V_in) | **211.62 µm** |
| M3, M4 | 1.25 V (V_b1) | **193.47 µm** |
| M5, M6 | 0.7 V (V_b2) | **293.22 µm** |
| M7, M8 | 1.0 V | **177.17 µm** |
| M9 | 0.65 V | **148.82 µm** |
| Mb1 | — | **37.2 µm** |
| Mb2 | — | **35.43 µm** |

All transistors: L = 0.5 µm

---

## Complete Schematic

![Complete Schematic](images/page_09_img1.png)

---

## Analysis Procedure

1. **DC Analysis** — ADE → dc → Enable DC Operating Points → Tools → Annotate → DC Node Voltages
2. **Transient Analysis** — Stop Time = 5 ms, conservative accuracy → Results → Direct Plot → Transient Signal
3. **AC Analysis** — Frequency: 1 Hz to 10 GHz
4. **Pole-Zero Analysis** — ADE → pz → set positive/negative output nodes, input source → Results → Direct Plot → AC Gain and Phase
5. **Gain** — Calculator: dB20(vf(output) / (vf(Vin+) − vf(Vin−))) → send to ADE-L
6. **Phase** — Same process, click phase from Functions panel

---

## Observations

### Magnitude-Phase (Bode) Plot

Gain in dB and phase vs frequency. Unity-gain and −3 dB frequencies marked:

![Magnitude Phase Plot](images/page_11_img1.png)

---

### Transient Response — First Bias Point

![Transient Response](images/page_11_img2.png)

---

### Transient Response — Second Bias Point

![Transient Response Second Bias](images/page_12_img1.png)

---

### Pole-Zero Analysis Report

Three poles, one zero — all in LHP. DC gain = 9.79 × 10²:

![Pole-Zero Analysis](images/page_12_img2.png)

---

## Calculations

$$H(S) = \frac{k\left(1 + \dfrac{S}{\omega_Z}\right)}{\left(1 + \dfrac{S}{\omega_{P1}}\right)\left(1 + \dfrac{S}{\omega_{P2}}\right)\left(1 + \dfrac{S}{\omega_{P3}}\right)}$$

**k = 59.81 dB = 979 V/V** (DC gain)

| Pole / Zero | Frequency | ω (rad/s) |
|-------------|-----------|-----------|
| Dominant pole p1 | −1.9 × 10⁵ Hz | −1.19 × 10⁶ rad/s |
| Second pole p2 | −1.15 × 10⁹ Hz | −7.23 × 10⁹ rad/s |
| Third pole p3 | −2.29 × 10⁹ Hz | −1.44 × 10¹⁰ rad/s |
| Zero z1 | −1.14 × 10⁹ Hz | LHP zero |

$$\therefore H(S) = \frac{979\left(\dfrac{s}{1.14 \times 10^9} + 1\right)}{\left(\dfrac{s}{1.9 \times 10^5} + 1\right)\left(\dfrac{s}{1.15 \times 10^9} + 1\right)\left(\dfrac{s}{2.29 \times 10^9} + 1\right)}$$

The second pole (1.15 GHz) and zero (1.14 GHz) are nearly coincident and cancel. The third pole at 2.29 GHz has minimal influence. Simplified dominant-pole approximation:

$$H(S) \approx \frac{979}{\left(\dfrac{s}{1.9 \times 10^5} + 1\right)}$$

All three poles and the zero are located in the left half of the s-plane — the open-loop system is **internally stable**. Phase asymptotically approaches −180°, and under unity feedback the system exhibits a very large gain margin with no tendency toward instability.

---

### Root Locus Plot

All poles lie on the negative real axis — no complex poles, no tendency toward oscillation:

![Root Locus Plot](images/page_13_img1.png)

---

## Results

| Metric | Value |
|--------|-------|
| Maximum Differential Gain | **59.81 dB (≈ 979 V/V)** |
| Phase Margin | **95.54°** |
| Unity-Gain Frequency f_0dB | **191.13 MHz** |
| −3 dB Bandwidth f_3dB | **190.87 kHz** |
| Power | **< 5 mW** ✓ |

## Inference

The telescopic cascode amplifier was successfully designed and simulated using PDM, achieving a differential gain of 59.81 dB (≈ 979 V/V), near the 1000 V/V target. The large phase margin of 95.54° indicates excellent stability — far beyond the typical 60° minimum. The unity-gain frequency at 191 MHz with a −3 dB bandwidth of only 190.87 kHz reflects the fundamental gain-bandwidth tradeoff: stacking transistors for high gain compresses the bandwidth. This topology is ideal for precision low-frequency applications where power efficiency and gain are paramount over bandwidth.
