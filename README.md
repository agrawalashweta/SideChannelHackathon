# Bit by Bit 2025: Side Channel Hackathon
This repository contains our work for the Bit-by-Bit 2025 Side Channel Analysis Hackathon. The project focuses on implementing and experimenting with Correlation Power Analysis (CPA) attacks on the AES-128 encryption algorithm.

## Problem Statement

The challenge consisted of two tasks:

Task 1 – Simulated Power Traces

Provided idealized traces (noise-free).

Objective: Recover the full 16-byte AES key.

Task 2 – Real Hardware Power Traces

Provided real noisy traces collected from an unmasked AES implementation.

Objective: Recover the 16-byte AES key under realistic conditions, including alignment errors, noise, and jitter.

(See Problem_Statement.pdf
 for full details.)

## Repository Structure
.
├── Problem_Statement.pdf         # Hackathon problem statement
├── Hackathon_Task1.ipynb         # Solution notebook for Task 1 (simulated traces)
├── Hackathon_Task2.ipynb         # Solution notebook for Task 2 (real traces)
├── traces/                       # Provided trace files
│   ├── simulated_traces.csv
│   └── real_power_trace.csv
├── k0_rankings/                  # Ranked key-byte guesses for round key 0
│   ├── byte_00.txt
│   ├── byte_01.txt
│   └── ... byte_15.txt
├── k10_rankings/                 # Ranked key-byte guesses for round key 10
│   ├── byte_00.txt
│   ├── byte_01.txt
│   └── ... byte_15.txt
├── final_key_task1.txt           # Final recovered AES key (Task 1)
└── final_key_task2.txt           # Final recovered AES key (Task 2)


## Results

Task 1 (Simulated): Successfully recovered the complete AES key under clean conditions.

Task 2 (Real): Applied preprocessing + CPA, generated ranking files for k0, and recovered the AES key despite noise and jitter.

🚀 How to Run

Clone the repo:

git clone https://github.com/<username>/SideChannelHackathon.git
cd SideChannelHackathon


Open and run the notebooks (Hackathon_task1.ipynb, Hackathon_task2.ipynb) in Jupyter.

Outputs:

Final recovered AES keys (final_key_task1.txt, final_key_task2.txt).

## References

Side Channel Hackathon (2025) – Problem Statement

Correlation Power Analysis (CPA) methodology

Wavelet denoising and SNR analysis for side-channel preprocessing
