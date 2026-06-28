# Experiment 2 — Current Mirror Circuits

**Course:** MAVLD504 — Analog IC Design Lab  
**Tool:** Cadence Virtuoso | **Process:** UMC 180 nm CMOS  
**Author:** Syed Faheem (25MVD0030)

---

## Aim

1. To design and simulate a **simple current mirror** circuit
2. To design and simulate a **cascode current mirror** circuit
3. To design and simulate a **common-source amplifier with current-source load** achieving A_V > 20 dB, C_L = 1 pF, and ω_u = 2π × 100 MHz using the Look-Up Table method

---

## Tools Required

- Cadence Virtuoso | UMC 180 nm CMOS

---

---

# Part 1 — Simple Current Mirror

## Introduction

A current mirror replicates a reference current to bias other transistors. Two matched NMOS transistors share the same V_GS — M1 is diode-connected (sets V_GS), M2 copies the same V_GS to mirror the current. Output resistance is limited to r_ds2, causing I_out to drift with V_DS.

![Simple Current Mirror Circuit](images/page_02_img1.png)

**Current expressions:**

$$I_{in} = \frac{1}{2}\mu_n C_{ox}\left(\frac{W}{L}\right)_1 V_{OV}^2$$

$$I_{out} = \frac{1}{2}\mu_n C_{ox}\left(\frac{W}{L}\right)_2 V_{OV}^2$$

$$I_{out} = \frac{(W/L)_1}{(W/L)_2} I_{in}$$

## Small Signal Analysis

### Input Resistance (Q1 — Diode Connected)

![Small Signal Model Q1](images/page_03_img1.jpeg)

$$r_{in} = \frac{1}{gm_1 + gds_1}$$

### Output Resistance (Q2)

![Small Signal Model Q2](images/page_03_img2.jpeg)

Since V_gs2 = 0:

$$R_{out} = r_{ds2} = \frac{1}{gds_2}$$

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Transistor (W × L) | 240 nm × 180 nm |
| Reference Current I_ref | 50 µA |
| V_DD | 1.8 V |
| Model | Simulator default NMOS |

## Schematic

![Simple Current Mirror Schematic](images/page_04_img1.png)

## Simulation Procedure

**1. Plotting I_out vs V_DS**
- ADE-L → DC Analysis → sweep V_DS2 from 0 to 1.8 V
- Plot drain current I_out

**2. Plotting g_ds vs V_DS**
- Create `saveop.scs`: content = `save M0:all`
- ADE-L → Setup → Simulation Files → include saveop.scs
- Run DC sweep of V_DS
- Results Browser → dc folder → add gds to new subwindow

## Observations

### I_out vs V_DS

The current settles near 50 µA in saturation but has an upward slope due to channel-length modulation.

![Iout vs VDS](images/page_05_img1.png)

### g_ds vs V_DS

g_ds decreases and flattens as V_DS increases — shows the transistor moving deeper into saturation.

![gds vs VDS](images/page_05_img2.png)

### Schematic with DC Operating Point Annotation

![DC Operating Points](images/page_06_img1.png)

## Calculations

From I_out vs V_DS plot at design current 50 µA:
- **I_out = 50 µA → V_DS = 950.915 mV**
- **ΔI = 57.1 µA − 50 µA = 7.1 µA** (mirror error)

From g_ds vs V_DS at V_DS = 950.915 mV:
- **g_ds = 10.484 µS**

$$r_o = \frac{1}{g_{ds}} = \frac{1}{10.484\,\mu S} = 95.41\,k\Omega$$

## Results

| Metric | Value |
|--------|-------|
| Operating V_DS | **950.915 mV** |
| Mirror Error ΔI | **7.1 µA** |
| Output Resistance r_o | **95.41 kΩ** |

## Inference

The simple current mirror shows stable operation at 951 mV V_DS with a 95.41 kΩ output resistance. The small 7.1 µA mirror error confirms accurate current replication. The upward I_out slope in saturation is the fundamental limitation — improved by the cascode topology in Part 2.

---

---

# Part 2 — Cascode Current Mirror

## Introduction

The cascode mirror adds transistors M3 and M4 on top of the basic mirror (M1, M2). M4 fixes the drain voltage of M2 at a constant potential, eliminating channel-length modulation effects. Output resistance jumps from r_ds to ≈ g_m · r_o², a massive improvement.

![Cascode Current Mirror Circuit](images/page_08_img1.jpeg)

## Small Signal Model

M3 and M4 act as constant DC potential sources in small-signal. The equivalent circuit reduces to M4 cascode over M2:

![Small Signal Cascode](images/page_08_img2.jpeg)

![Equivalent Circuit](images/page_08_img3.jpeg)

**Output resistance derivation:**

$$i_t = g_{m4}v_{gs4} + \frac{v_t - (-v_{gs4})}{r_{o4}}, \quad v_{gs4} = -i_t \cdot r_{o2}$$

$$R_o = r_{o4}(1 + g_{m4}r_{o2}) + r_{o2}$$

$$R_o \approx g_{m4}r_{o2}r_{o4} = \frac{g_{m4}}{g_{ds2}\,g_{ds4}}$$

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Transistors (W × L) | 240 nm × 180 nm (all 4 identical) |
| Reference Current I_ref | 50 µA |
| V_DD | 1.8 V |

## Schematic

![Cascode Mirror Schematic](images/page_09_img1.png)

![Cascode Mirror with DC Points](images/page_09_img2.png)

## Observations

### I_out vs V_DS

The curve is dramatically flatter than the simple mirror — I_out holds at ≈ 49.85 µA across almost the entire supply range.

![Cascode Iout vs VDS](images/page_10_img1.png)

### g_ds, g_m vs V_DS

All three parameters (g_ds3, g_ds0, g_m0) shown together:

![gds and gm vs VDS](images/page_10_img2.png)

## Calculations

From I_out vs V_DS at V_DS = 1.8 V:
- **I_out = 49.848 µA ≈ 50 µA** ✓

From g_ds0 at operating point:
- **g_ds0 = 12.62 µS → r_o0 = 79.24 kΩ**

From g_ds3:
- **g_ds3 = 10.623 µS → r_o3 = 94.13 kΩ**

From g_m0:
- **g_m0 = 122.586 µS**

$$R_{out} = g_{m0} \times r_{o0} \times r_{o3} = 122.586\,\mu S \times 79.24\,k\Omega \times 94.13\,k\Omega$$

$$\boxed{R_{out} \approx 914.236\,k\Omega}$$

## Results

| Metric | Value |
|--------|-------|
| Output Current | **49.848 µA** |
| g_ds (bottom) | 12.62 µS |
| g_ds (cascode) | 10.623 µS |
| g_m (cascode) | 122.586 µS |
| **Output Resistance** | **914.236 kΩ** |

## Inference

The cascode mirror achieves ≈ 49.9 µA output current with 914 kΩ output resistance — a **10× improvement** over the simple mirror's 95 kΩ. The near-flat I_out curve confirms channel-length modulation is effectively suppressed.

---

---

# Part 3 — CS Amplifier with Cascode Current Mirror Load (Look-Up Table Method)

## Introduction

A common-source amplifier with a cascode current-source load achieves high voltage gain by maximizing output impedance. The LUT method sizes transistors directly from simulated curves rather than process equations, giving accurate results even in short-channel regimes.

## Circuit Diagram

![CS Amplifier with Current Mirror Load](images/page_12_img1.jpeg)

## Design Procedure

**Design targets:**

$$W_u = \frac{g_{m1}}{C_L} = 2\pi \times 100\,MHz \implies g_{m1} = 628\,\mu S$$

$$A_v = \frac{g_{m1}}{g_{ds1} + g_{ds2}} > 10 \quad (g_{ds1} \approx g_{ds2})$$

$$\frac{g_{m1}}{g_{ds1}} > 20 = 25$$

### Look-Up Table Plots

**NMOS schematics for LUT sweeps:**

![NMOS Design Schematic](images/page_13_img1.png)

![PMOS Design Schematic](images/page_13_img2.png)

---

#### 180 nm Length — NMOS g_m/g_ds vs g_m/I_D

At g_m/g_ds = 25, read off g_m/I_D:

![NMOS gm/gds vs gm/ID at 180nm](images/page_13_img3.jpeg)

**g_m/I_D = 12.528 V⁻¹** at g_m/g_ds = 25

---

#### 180 nm Length — NMOS I_D/W vs g_m/I_D

![NMOS ID/W vs gm/ID at 180nm](images/page_14_img1.jpeg)

At g_m/I_D = 12.528 V⁻¹ → **I_D/W = 15.37 A/m**

**NMOS sizing at 180 nm:**

$$I_D = \frac{g_m}{g_m/I_D} = \frac{628\,\mu S}{12.528} = 50.127\,\mu A$$

$$W = \frac{I_D}{I_D/W} = \frac{50.127\,\mu A}{15.37\,A/m} = 3.26\,\mu m$$

---

#### 180 nm — PMOS g_ds/I_S vs I_S/W

![PMOS gds/IS vs IS/W at 180nm](images/page_15_img1.png)

With g_ds/I_S = 498.74 m at 180 nm, W cannot be determined → move to **240 nm length.**

---

#### 240 nm Length — NMOS g_m/g_ds vs g_m/I_D

![NMOS gm/gds vs gm/ID at 240nm](images/page_15_img2.png)

At g_m/g_ds = 25 → **g_m/I_D = 4.64 V⁻¹**

---

#### 240 nm Length — NMOS I_D/W vs g_m/I_D

![NMOS ID/W vs gm/ID at 240nm](images/page_16_img1.jpeg)

At g_m/I_D = 4.64 V⁻¹ → **I_D/W = 70.55 A/m**

$$I_D = \frac{g_m}{g_m/I_D} = \frac{628\,\mu S}{4.64} = 135.34\,\mu A$$

$$W_{NMOS} = \frac{135.34\,\mu A}{70.55\,A/m} = 1.91\,\mu m$$

---

#### 240 nm Length — PMOS g_ds/I_S vs I_S/W

![PMOS gds/IS vs IS/W at 240nm](images/page_16_img2.jpeg)

g_ds/I_S = 25 µ / 135.34 µ = **184.95 m**

For two values of g_ds/I_S — transition frequencies compared:

![PMOS fT comparison](images/page_17_img1.png)

| g_ds/I_S | f_T |
|----------|-----|
| 574.05 m | 2.22 GHz |
| **184.95 m** | **15.9 GHz** ✓ |

**→ Choose g_ds/I_S = 184.95 m for better f_T**

At I_S/W = 55.95 A/m:

$$W_{PMOS} = \frac{135.34\,\mu A}{55.95\,A/m} = 1.91\,\mu m$$

---

### LUT Summary Tables

**NMOS:**

| L | g_m/I_D | I_D | I_D/W | W |
|---|---------|-----|-------|---|
| 180 nm | 12.528 V⁻¹ | 50.127 µA | 15.37 A/m | 3.26 µm |
| **240 nm** | **4.64 V⁻¹** | **135.34 µA** | **70.55 A/m** | **1.91 µm** |

**PMOS:**

| L | g_ds/I_S | I_S | I_S/W | W |
|---|----------|-----|-------|---|
| 180 nm | 498.74 m | 50.127 µA | — | — |
| **240 nm** | **184.95 m** | **135.34 µA** | **55.95 A/m** | **1.91 µm** |

---

## Schematic with DC Operating Points

![CS Amp Schematic](images/page_18_img1.png)

## Observations

### AC Gain and Phase (Bode Plot)

0 dB frequency and −3 dB frequency marked:

![AC Gain Response](images/page_18_img2.png)

### Pole-Zero Analysis Report

![Pole-Zero Report](images/page_19_img1.png)

### Transient Response (V_in and V_out)

![Transient Response](images/page_19_img2.png)

### Root Locus Plot

![Root Locus](images/page_21_img1.png)

## Calculations and Transfer Function

$$H(S) = \frac{k\left(1 + \dfrac{S}{\omega_Z}\right)}{\left(1 + \dfrac{S}{\omega_{P1}}\right)\left(1 + \dfrac{S}{\omega_{P2}}\right)}$$

where **k = 21.2 dB = 11.48 V/V**

| Pole / Zero | Frequency | ω (rad/s) |
|-------------|-----------|-----------|
| Dominant pole p1 | −3.38 Hz | −21.24 rad/s |
| Second pole p2 | −7.42 MHz | −4.66 × 10⁷ rad/s |
| Zero z1 | +3.39 × 10⁹ Hz | RHP zero from C_gd |

$$\therefore H(S) = \frac{11.48\left(\dfrac{s}{3.39 \times 10^9} + 1\right)}{\left(\dfrac{s}{21.24} + 1\right)\left(\dfrac{s}{4.66 \times 10^7} + 1\right)}$$

**Phase Margin and Gain Margin:**
- Gain crossover frequency ω_gc = 86.15 MHz
- Phase at crossover = −264.24°
- **PM = φ − (−180°) = 95.76°**
- **GM ≈ 21.2 dB ≈ 11.48 V/V**

The root locus shows a single pole starting at −21.24 on the real axis, moving further left as gain increases — unconditionally stable.

## Results

| Metric | Value |
|--------|-------|
| Midband Gain | **22 dB (11.48 V/V)** |
| Unity-Gain Frequency | **86.15 MHz** |
| −3 dB Bandwidth | ≈ 7.2 MHz |
| Phase Margin | **95.76°** |
| Gain Margin | 21.2 dB |

## Inference

The CS amplifier with cascode current-source load meets A_V > 20 dB. The unity-gain frequency at 86.15 MHz (target: 100 MHz) is close to spec. A phase margin of 95.76° ensures excellent stability. The LUT-based design at 240 nm length gave better transistor widths than 180 nm, which couldn't yield a realizable PMOS width.
