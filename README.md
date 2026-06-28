# Analog IC Design — MAVLD504

**Process:** UMC 180 nm CMOS &nbsp;|&nbsp; **Tool:** Cadence Virtuoso (Spectre)  
**Author:** Syed Faheem &nbsp;·&nbsp; Reg. No. 25MVD0030  
**Supervisor:** Dr. Kumaravel S  
**Institution:** VIT University

---

## Overview

This repository contains six analog IC design projects built progressively from device-level characterization up to a fully differential high-gain amplifier. Each experiment has a clear design goal, a complete hand-calculation derivation, simulation schematics, all waveforms, and extracted transfer functions. All designs are implemented in UMC 180 nm CMOS and verified in Cadence Virtuoso.

The progression follows a deliberate arc:

```
Characterize the device
    → Build a reliable current source
        → Amplify with a cascode stage
            → Add differential rejection
                → Close the loop with two stages
                    → Push gain to the limit with a telescopic cascode
```

---

## Experiments

| # | Experiment | Key Technique | Highlight Result |
|---|-----------|---------------|-----------------|
| 1 | [MOS Transistor Characterization](experiments/exp1_mos_characteristics/README.md) | I-V sweeps, g_m/I_D LUT | λ_n = 0.084 V⁻¹, λ_p = 0.092 V⁻¹ |
| 2 | [Current Mirror Circuits](experiments/exp3_current_mirror/README.md) | Small-signal analysis, LUT sizing | Cascode R_out = 914 kΩ (10× improvement) |
| 3 | [Cascode Amplifier](experiments/exp4_cascode_amplifier/README.md) | g_m/I_D methodology + PDM | 69.68 dB with current source load |
| 4 | [Differential Amplifier](experiments/exp5_differential_amplifier/README.md) | ICMR + SR constraints | 40.88 dB, PM = 84°, noise = 2.24 nV/√Hz |
| 5 | [Two-Stage Op-Amp](experiments/exp6_two_stage_opamp/README.md) | Miller compensation + nulling resistor | 66.96 dB, PM = 69.93°, GBW = 46 MHz |
| 6 | [Telescopic Cascode Amplifier](experiments/exp7_telescopic_cascode/README.md) | Fully differential PDM | 59.81 dB, PM = 95.54°, < 5 mW |

---

## Repository Structure

```
Analog-IC-design/
│
├── README.md
│
└── experiments/
    ├── exp1_mos_characteristics/
    │   ├── README.md
    │   └── images/              ← All schematics, plots, waveforms from report
    │
    ├── exp3_current_mirror/
    │   ├── README.md
    │   └── images/
    │
    ├── exp4_cascode_amplifier/
    │   ├── README.md
    │   └── images/
    │
    ├── exp5_differential_amplifier/
    │   ├── README.md
    │   └── images/
    │
    ├── exp6_two_stage_opamp/
    │   ├── README.md
    │   └── images/
    │
    └── exp7_telescopic_cascode/
        ├── README.md
        └── images/
```

---

## Design Methods

### g_m/I_D Methodology
Used in Experiments 1, 2, 3. Sizes transistors from simulation-derived lookup tables (I_D/W vs g_m/I_D, f_T vs g_m/I_D) rather than process equations. Gives accurate results in short-channel regimes where the square-law approximation breaks down.

### Potential Distribution Method (PDM)
Used in Experiments 3b, 6. Distributes node voltages across the supply in equal steps (each equal to V_DSat ≈ 0.3 V) to keep all transistors in saturation with maximum output swing. Each transistor width is then read from an I_D vs W simulation curve.

### Miller Compensation
Used in Experiment 5. Feedback capacitor C_c between Stage 2 output and input splits the two poles of a two-stage amplifier apart. The nulling resistor R_z moves the RHP zero (from C_c feedforward) into the LHP, boosting phase margin.

---

## Process Parameters (UMC 180 nm)

| Parameter | NMOS | PMOS |
|-----------|------|------|
| Threshold Voltage V_TH | 0.45 V | −0.45 V |
| µ C_ox | 258 µA/V² | 94 µA/V² |
| Channel-Length Modulation λ | 0.084 V⁻¹ | 0.092 V⁻¹ |
| Supply Voltage V_DD | 1.8 V | 1.8 V |
| Min Channel Length | 180 nm | 180 nm |
