# pro-datasets

## Datasets for "Fault Diagnosis Based on Self-Supervised Time-Frequency Graph Reconstruction Using Fourier-Attention Fusion Network"

This repository documents the datasets used in the paper:

> **Fault Diagnosis Based on Self-Supervised Time-Frequency Graph Reconstruction Using Fourier-Attention Fusion Network**

---

## Datasets

The following publicly available bearing fault diagnosis datasets are used in this paper.

---

### 1. CWRU – Case Western Reserve University Bearing Dataset

**Website:** https://engineering.case.edu/bearingdatacenter

The CWRU bearing dataset is the most widely used benchmark in rolling element bearing fault diagnosis. Vibration signals were collected from a motor drive end and fan end using accelerometers under four load conditions (0, 1, 2, and 3 horsepower). The dataset contains four health conditions:

| Condition | Description |
|-----------|-------------|
| Normal | No defect |
| Inner Race Fault | Defect on the inner raceway |
| Outer Race Fault | Defect on the outer raceway (positions: 3 o'clock, 6 o'clock, 12 o'clock) |
| Ball Fault | Defect on the rolling element |

Fault diameters of 0.007, 0.014, and 0.021 inches are available for each fault type.

**Sampling rate:** 12 kHz (drive-end) / 48 kHz (drive-end, high resolution)

**Download:** https://engineering.case.edu/bearingdatacenter/download-data-file

---

### 2. MFPT – Machinery Failure Prevention Technology Bearing Dataset

**Website:** https://www.mfpt.org/fault-data-sets/

The MFPT dataset was provided by the Machinery Failure Prevention Technology society. Vibration data were collected from a test rig with a single-point defect bearing under various load conditions. The dataset includes:

| Condition | Files | Shaft Speed | Load |
|-----------|-------|-------------|------|
| Normal (Baseline) | 3 | 25 Hz | 270 lbs |
| Outer Race Fault | 7 | 25 Hz | 25–300 lbs |
| Inner Race Fault | 7 | various | various |
| Real-world faults | 3 | various | various |

**Sampling rate:** 97,656 Hz (high-resolution) and 48,828 Hz

**Download:** https://www.mfpt.org/fault-data-sets/

---

### 3. PU – Paderborn University Bearing Dataset

**Website:** https://mb.uni-paderborn.de/kat/forschung/kat-datacenter/bearing-datacenter/data-sets-and-download/

The Paderborn University (KAT) bearing dataset provides a large variety of operating conditions and damage types. Bearings were damaged both artificially (using an electric discharge machine and drilling) and through accelerated lifetime tests. The dataset includes:

| Condition | Count | Description |
|-----------|-------|-------------|
| Healthy | 6 | Undamaged bearings |
| Artificial Damage | 12 | Outer race and inner race faults created artificially |
| Real Damage | 14 | Real fatigue damage from accelerated lifetime tests |

**Key features:**
- Multiple damage types and severities
- Four operating conditions: rotational speed (900/1500 rpm) × load torque (0.1/0.7 Nm)
- 20 measurements per bearing per operating condition

**Sampling rate:** 64 kHz

**Download:** https://mb.uni-paderborn.de/kat/forschung/kat-datacenter/bearing-datacenter/data-sets-and-download/

---

## Data Preprocessing

For the time-frequency graph reconstruction framework in this paper, each raw vibration signal sample is transformed using the **Short-Time Fourier Transform (STFT)** to produce a 2-D time-frequency representation. The resulting spectrogram is then used to construct a graph, where:

- **Nodes** represent time-frequency bins or local spectral features.
- **Edges** encode similarity or spatial relationships between nodes.

The graph is then fed into the **Fourier-Attention Fusion Network** for self-supervised reconstruction and downstream fault classification.

---

## Citation

If you use any of these datasets, please cite the original dataset sources as well as the paper.

**CWRU Dataset:**
```
Loparo, K. A. Case Western Reserve University Bearing Data Center.
Available at: https://engineering.case.edu/bearingdatacenter
```

**MFPT Dataset:**
```
Bechhoefer, E. (2013). A quick introduction to bearing envelope analysis.
MFPT Bearing Fault Dataset. Available at: https://www.mfpt.org/fault-data-sets/
```

**PU Dataset:**
```
Lessmeier, C., Kimotho, J. K., Zimmer, D., & Sextro, W. (2016).
Condition monitoring of bearing damage in electromechanical drive systems by using motor current signals
of electric motors: A benchmark data set for data-driven classification.
In PHM Society European Conference (Vol. 3, No. 1).
```
