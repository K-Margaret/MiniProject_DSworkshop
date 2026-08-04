# Spiking Neuron Simulation & ERP Analysis

## 📖 Overview
This repository contains a Jupyter Notebook developed as part of the **"Data Science and Advanced Python Concepts Workshop for Neuroscience"** course at Bar-Ilan University, during the first year of the **Neurodata Erasmus Mundus Joint Master Degree**.

The project demonstrates foundational computational neuroscience concepts by simulating neuron firing patterns from scratch and analyzing their Inter-Spike Intervals (ISI). Additionally, it includes a practical Exploratory Data Analysis (EDA) section to demonstrate data wrangling and cleaning skills.

## 🧠 Key Components
### 1. Neural Data Simulation & Analysis
- **From-Scratch Implementation**: Generated synthetic spike trains for three distinct neuron types: regular firing (no noise), regular firing (with Gaussian noise), and bursting neurons.
- **ISI Histogram Analysis**: Calculated and visualized Inter-Spike Intervals (ISI) to distinguish between firing patterns (e.g., identifying single-peak vs. multi-peak distributions).
- **Synthetic Neuron Classification**: Created a custom noisy neuron model and successfully classified it based on its resulting ISI distribution.

### 2. Exploratory Data Analysis (EDA) & Wrangling
- Analyzed a real-world laptop pricing dataset to practice core data science workflows.
- Grouped and aggregated data to find median prices by company and OS family.
- Identified and evaluated outliers across different RAM categories using boxplots.
- Used regular expressions (re) and string manipulation to cleanly extract structured "Storage Type" features from messy, combined text fields (e.g., extracting "SSD" and "HDD" from "256GB SSD + 1TB HDD").

## 📂 Project Structure
```text
├── src/
│   └── neuron_simulation_erp.ipynb  # Main Jupyter Notebook containing the simulation, processing, and visualization logic
└── README.md
```

## 🛠️ Tech Stack
- **Language**: Python 3
- **Libraries**: NumPy (numerical operations), Matplotlib (visualization), Pandas (data manipulation), re (regular expressions)
- **Environment**: Jupyter Notebook / Google Colab
