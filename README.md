# SEA Energy Consumption

This repository contains a Numerical Analysis project on estimating cumulative energy consumption in selected Southeast Asian countries using numerical integration methods.

The project uses annual energy consumption data from **1980 to 2024** and applies three numerical integration techniques:

- **Trapezoidal Rule**
- **Simpson’s Rule**
- **Gaussian Quadrature**

The main goal is to compare these methods in approximating total energy consumption over time and to analyze how close their results are when applied to real-world data.

## Repository Contents

- `sea_energy_cons.ipynb` — Jupyter Notebook containing the full workflow
- `energy_consumption_data.csv` — dataset used in the project

## Project Workflow

The notebook performs the following steps:

1. Imports the required Python libraries such as **Pandas**, **NumPy**, **Matplotlib**, and SciPy integration tools.
2. Loads the raw CSV dataset.
3. Cleans and restructures the data into a tidy format with the columns:
   - `Country`
   - `Year`
   - `Type`
   - `Amount`
4. Filters the dataset to focus on energy-related values, especially **Consumption**.
5. Applies numerical integration methods to each country and energy type:
   - Trapezoidal Rule
   - Simpson’s Rule
   - Gaussian Quadrature
6. Produces a comparison table of the approximated cumulative values.

## Methods Used

### 1. Trapezoidal Rule
This method approximates the area under the curve using trapezoids formed between consecutive data points.

### 2. Simpson’s Rule
This method uses quadratic interpolation, which often provides better accuracy for smooth datasets.

### 3. Gaussian Quadrature
This method approximates the integral using weighted function values at selected nodes and is included for comparison with the other classical numerical integration methods.

## Requirements

To run the notebook, install the following Python packages:

```bash
pip install pandas numpy matplotlib scipy notebook
