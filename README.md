# HertzNeuro Open Black-Box Benchmarking Protocol (v1.0)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25465383.svg)](https://doi.org/10.5281/zenodo.25465383)
[![OSF Registration](https://img.shields.io/badge/OSF_Registry-osf.io%2Fnejdu-337AB7?logo=osf&logoColor=white)](https://osf.io/nejdu/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--4867--7784-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0006-4867-7784)
[![License: CC BY 4.0](https://img.shields.io/badge/Protocol_License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Independent black-box benchmarking specification for evaluating **HertzNeuro**, a real-time 64-bit WebAudio acoustic and vibro-somatic synthesis platform designed for non-medical wellness, auditory focus, and relaxation.

> **Important IP & Scope Notice:** All HertzNeuro application source code, synthesis parameters, and proprietary DSP algorithms remain closed-source. This repository publishes **only** the open external testing methodology (licensed under CC BY 4.0) so independent audio engineers and physiological researchers can audit external outputs reproducibly. HertzNeuro is a non-medical tool and does not diagnose, treat, cure, or prevent any medical condition.

---

## Official Links & Permanent Identifiers

- **Official Platform:** [https://hertzneuro.com](https://hertzneuro.com)
- **Science & Acoustic Engineering Specification:** [https://hertzneuro.com/science](https://hertzneuro.com/science)
- **Canonical Technical Note (Zenodo DOI):** [https://doi.org/10.5281/zenodo.25465383](https://doi.org/10.5281/zenodo.25465383)
- **OSF Preregistration:** [https://osf.io/nejdu/](https://osf.io/nejdu/)
- **Protocol PDF (direct in this repo):** [`HertzNeuro_Open_Benchmark_Protocol_v1.0.pdf`](./HertzNeuro_Open_Benchmark_Protocol_v1.0.pdf)
- **Author ORCID (Julien Pouget):** [https://orcid.org/0009-0006-4867-7784](https://orcid.org/0009-0006-4867-7784)

---

## Evaluation Tracks (Black-Box Level 1)

| Track | Domain | Target Metrics |
| :--- | :--- | :--- |
| **Track A** | 64-Bit WebAudio Phase & Frequency Metrology | Carrier frequency drift (mHz), interaural phase continuity, THD+N via loopback audio interface |
| **Track B** | Vibro-Somatic Actuator Safety (ISO 2631-1) | RMS acceleration bounds, frequency-weighted vibration exposure, thermal and excursion ceilings |
| **Track C** | Local Vocal FFT Latency & Privacy | End-to-end client-side FFT latency, zero external audio transmission verification |
| **Track D** | Closed-Loop HRV & EEG Exploratory Protocol | RMSSD / SDNN (HRV), resting-state vs session bandpower (consumer/clinical EEG) under randomized sham-controlled conditions |

---

## Open Call for Independent Laboratories & Reviewers

Independent audio engineers, university laboratories, and hardware reviewers testing HRV sensors or EEG headsets (OpenBCI, Muse, Emotiv, clinical systems) can request complimentary **Researcher Access** by writing to:

**`support@hertzneuro.com`**

---

## How to Cite

> Pouget, J. (2026). *Open Black-Box Benchmarking Protocol for a 64-Bit Real-Time Acoustic and Vibro-Somatic Synthesis Engine: Phase Metrology, ISO 2631-1 Actuator Safety, Local Vocal FFT, and Closed-Loop HRV / EEG Evaluation* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25465383
