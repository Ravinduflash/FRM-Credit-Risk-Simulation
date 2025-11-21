# FRM Assignment 02: Credit Risk Simulation

## Overview
This repository contains a Python-based **Monte Carlo simulation** designed to assess the credit risk of a 5-year corporate loan facility. The project was completed as part of the Financial Risk Management (FRM) Assignment 02.

The simulation models stochastic default probabilities, simulates monthly loan performance over 100,000 iterations, and calculates key risk metrics to determine the necessary capital reserves.

## Features
- **Stochastic PD Generation**: Annual Probability of Default (PD) is modeled using a Log-Normal distribution based on provided mean and standard deviation parameters.
- **Monthly Simulation**: Converts annual PDs to monthly conditional PDs to simulate default events at a granular level.
- **Amortization Schedule**: Calculates the Exposure at Default (EAD) for each month based on the loan's amortization.
- **Loss Distribution Fitting**: Fits various statistical distributions (Normal, Log-Normal, Gamma, Beta) to the simulated positive losses to identify the best fit (Beta distribution).
- **Risk Metrics Calculation**:
  - **Expected Loss (EL)**: Both Conditional (Loss Given Default) and Unconditional (Portfolio Average).
  - **Value at Risk (VaR)**: 95% VaR representing the worst-case loss scenario.
  - **Additional Reserve**: The capital buffer required over and above the Expected Loss.
- **Visualizations**:
  - Simulated PD distributions.
  - Default timing analysis.
  - Loss severity distribution with overlaid Risk Metrics.

## Key Results

| Metric | Conditional (Severity) | Unconditional (Portfolio) |
| :--- | :--- | :--- |
| **Expected Loss (EL)** | ~$192,727 | ~$655 |
| **VaR (95%)** | ~$340,709 | $0 |
| **Additional Buffer** | ~$147,983 | $0 |

> **Note**: The "Unconditional" metrics reflect the true portfolio risk, which is low due to the low probability of default (<0.4%). The "Conditional" metrics characterize the severity of the loss *if a default occurs*.

## Technologies Used
- **Python 3.x**
- **Jupyter Notebook**
- **Libraries**: `numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn`

## Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/Ravinduflash/FRM-Credit-Risk-Simulation.git
   ```
2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook assignment_02.ipynb
   ```
3. Run all cells to execute the simulation and generate the results.

## Student Information
- **Index Number**: 216030C
