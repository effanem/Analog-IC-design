# Experiment 1 — Simulation of NMOS and PMOS Characteristics

**Course:** MAVLD504 — Analog IC Design Lab  
**Tool:** Cadence Virtuoso | **Process:** UMC 180 nm CMOS  
**Author:** Syed Faheem (25MVD0030)

---

## Objective

To create and study the following plots for NMOS and PMOS transistors:
- I_D vs V_GS (Transfer Characteristic)
- I_D vs V_DS (Output Characteristic)
- I_D/W and f_T vs g_m/I_D (Design Chart)

---

## Tools Required

- Cadence Virtuoso (EDA Tool)
- UMC 180 nm CMOS Technology Library

---

## Introduction

Before designing any analog circuit, the transistor's behavior in silicon must be fully characterized. This experiment builds the foundational lookup tables and characteristic curves for NMOS and PMOS devices that every subsequent design in this repository relies on. The g_m/I_D design methodology uses these curves to size transistors directly from simulation rather than relying on inaccurate short-channel square-law approximations.

---

## Circuit Diagrams

### NMOS Testbench Schematic

- Transistor: `n_18_mm` from UMC_18_CMOS library
- Gate connected to V_GS voltage source
- Drain connected to V_DS voltage source
- Source and Bulk to ground / V_BS

![NMOS Schematic](images/page_05_full.png)

### PMOS Testbench Schematic

- Transistor: `p_18_mm` from UMC_18_CMOS library
- Source and Bulk connected to V_DD
- Gate driven by V_SG, Drain by V_SD

![PMOS Schematic](images/page_06_full.png)

---

## Simulation Procedure

### 1. I_D vs V_GS Plot (Transfer Characteristic)
- DC sweep: V_GS from 0 V to 1.8 V
- V_DS fixed at 0.5 V
- Parametric sweep of V_BS: 0, 0.4, 0.9, 1.35, 1.8 V (captures body effect)
- For PMOS: sweep V_SG (0 to 1.8 V), V_SD = 0.5 V, parametric V_SB

### 2. I_D vs V_DS Plot (Output Characteristic)
- DC sweep: V_DS from 0 V to 1.8 V
- Parametric sweep of V_GS: 0 V to 1.8 V

### 3. I_D/W and f_T vs g_m/I_D Plot
- Save all operating point parameters: create `saveop.scs` with `save M0:all`
- Load file in ADE-L: Setup → Simulation Files → Stimulus Files
- Run DC sweep on V_GS with V_DS fixed, V_BS = 0
- In Results Browser → DC folder: retrieve gm, I_D, W, gmoverid, Cgg
- Compute in Calculator:
  - `I_D / W`
  - `f_T = gm / (2π × Cgg)`
- Plot as Y vs Y with x-axis = `M0:gmoverid`

---

## Observations

### NMOS — I_D vs V_GS (Transfer Characteristic)

Multiple curves shown for different V_BS values. As V_BS increases (body effect), threshold voltage V_TH shifts upward and drain current reduces for the same V_GS.

![NMOS ID vs VGS](images/page_06_img1.png)

---

### NMOS — I_D vs V_DS (Output Characteristic)

Clearly shows triode and saturation regions. The slope in saturation reflects channel-length modulation (λ). Higher V_GS curves carry higher saturation current.

![NMOS ID vs VDS](images/page_07_img1.jpeg)

---

### NMOS — I_D/W and f_T vs g_m/I_D

The core design chart. Left axis = f_T (speed), right axis = I_D/W (current density). As g_m/I_D increases (weaker inversion), current efficiency improves but speed degrades.

![NMOS fT and ID/W vs gm/ID](images/page_07_img2.png)

---

### PMOS — I_D vs V_SG (Transfer Characteristic)

Same structure as NMOS but mirrored polarity. Body effect shifts threshold with increasing V_SB.

![PMOS ID vs VSG](images/page_08_img1.png)

---

### PMOS — I_D vs V_SD (Output Characteristic)

![PMOS ID vs VSD](images/page_08_img2.png)

---

### PMOS — I_D/W and f_T vs g_m/I_D

![PMOS fT and ID/W vs gm/ID](images/page_09_img1.png)

---

## Calculations

**Channel Length Modulation Factor:**

$$\lambda = \frac{I_{D2} - I_{D1}}{I_{D1}V_{DS2} - I_{D2}V_{DS1}}$$

**NMOS:**

$$\lambda = \frac{322\,\mu A - 311.45\,\mu A}{(311.45\,\mu A \times 1.8\,V) - (322\,\mu A \times 1.35\,V)} = 0.084\,V^{-1}$$

**PMOS:**

$$\lambda = \frac{70.5\,\mu A - 68\,\mu A}{(68\,\mu A \times 1.8\,V) - (70.5\,\mu A \times 1.35\,V)} = 0.092\,V^{-1}$$

---

## Results

| Parameter | NMOS | PMOS |
|-----------|------|------|
| Threshold Voltage V_TH | **≈ 0.45 V** | **≈ −0.45 V** |
| Channel Length Modulation λ | **0.084 V⁻¹** | **0.092 V⁻¹** |
| Supply Voltage V_DD | 1.8 V | 1.8 V |

The I/V characteristics, f_T and I_D/W vs g_m/I_D plots were successfully simulated and analyzed for both NMOS and PMOS transistors in UMC 180 nm.

---

## How to Read the g_m/I_D Chart

| g_m/I_D Range | Inversion Region | Trade-off |
|---------------|-----------------|-----------|
| > 20 V⁻¹ | Weak (subthreshold) | Maximum current efficiency, low f_T |
| 10–20 V⁻¹ | Moderate | Balanced — used in most designs |
| < 10 V⁻¹ | Strong inversion | Maximum speed, poor efficiency |

These curves directly feed into transistor sizing in Experiments 3, 4, 5, and 6.
