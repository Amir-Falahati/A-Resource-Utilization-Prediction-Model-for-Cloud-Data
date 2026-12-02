# A-Resource-Utilization-Prediction-Model-for-Cloud-Data
# FLGAPSONN: CPU Usage Prediction

An experimental implementation of CPU usage prediction for cloud data centers using a Functional Link Neural Network (FLNN) and evolutionary optimization algorithms.

This project is inspired by the research paper:

**A Resource Utilization Prediction Model for Cloud Data Centers Using Evolutionary Algorithms and Machine Learning Techniques**

The project explores and compares different optimization strategies for predicting CPU utilization using historical resource usage data.

## Project Overview

Accurate resource utilization prediction can help cloud data centers improve resource management, workload allocation, and system efficiency.

This project implements and compares four approaches:

- **FLNN:** Functional Link Neural Network with Least Squares optimization.
- **FLGANN:** Functional Link Neural Network optimized using a Genetic Algorithm (GA).
- **FLPSONN:** Functional Link Neural Network optimized using Particle Swarm Optimization (PSO).
- **FLGAPSONN:** A hybrid approach that uses the final GA population to initialize PSO.

The main objective is to investigate how evolutionary optimization techniques affect CPU usage prediction performance.

## Dataset

The project uses a Google Cluster Trace-based dataset containing resource utilization measurements.

Dataset file:

`instance_usage_grouped_300_seconds_month (1).csv`

The following variables are used:

| Feature | Description |
|---|---|
| `avg_cpu` | Average CPU utilization |
| `avg_mem` | Average memory utilization |
| `avg_assigned_mem` | Average assigned memory |
| `avg_cycles_per_instruction` | Average cycles per instruction (CPI) |

**Prediction target:** `avg_cpu`

The dataset is expected to be available locally alongside the notebook.

## Methodology

### 1. Data Preprocessing

- Load and inspect the dataset.
- Select the required features.
- Convert columns to numeric values.
- Handle missing and infinite values.
- Prepare sequential samples using a sliding window.

### 2. Sliding Window

A window size of 5 is used to construct sequential input samples.

Each input sample contains the resource utilization information from the previous five time steps. The target is the CPU utilization at the current time step.

### 3. Data Splitting and Normalization

The dataset is divided while preserving its row order:

- 70% Training
- 15% Validation
- 15% Testing

Min-Max normalization is applied to the input and target variables. Scalers are fitted using training data only.

### 4. Feature Expansion (FLNN)

The original input features are expanded using four transformations:

- Original value
- Sine
- Cosine
- Squared value

This allows the FLNN to represent nonlinear relationships without using hidden layers.

### 5. Optimization Algorithms

**FLNN – Least Squares**

The model weights are calculated using the least squares method and used as a baseline.

**Genetic Algorithm (GA)**

GA searches for suitable model weights and bias by minimizing the training prediction error.

Main configuration:
- Generations: 50
- Population size: 20
- Parents mating: 10

**Particle Swarm Optimization (PSO)**

PSO independently searches for optimal model parameters using a population of particles.

Main configuration:
- Number of particles: 20
- Iterations: 50
- Cognitive coefficient (`c1`): 1.5
- Social coefficient (`c2`): 1.5
- Inertia weight (`w`): 0.7

**Hybrid GA-PSO (FLGAPSONN)**

The hybrid approach uses the final population obtained from GA as the initial particle positions for PSO. This connects the two optimization stages.

## Evaluation Metrics

All approaches are evaluated on the same test dataset using:

- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Penalizes larger prediction errors more heavily.
- **R² Score:** Measures how well the predictions explain the variance in the target values.

Lower MAE and RMSE values indicate better prediction performance. A higher R² score generally indicates a better fit.

## Project Structure

```text
FLGAPSONN/
│
├── easy_paper.ipynb
├── instance_usage_grouped_300_seconds_month (1).csv
│
└── results/
    ├── model_comparison.csv
    ├── best_model_prediction.png
    ├── model_comparison_mae.png
    ├── ga_fitness.png
    └── pso_hybrid_cost.png
```

The `results/` directory is created automatically when the notebook is executed.

## Requirements

- Python 3.11
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- PyGAD
- PySwarms

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/FLGAPSONN.git
cd FLGAPSONN
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn pygad pyswarms
```

## How to Run

1. Make sure the dataset CSV file is available in the project directory.
2. Open `easy_paper.ipynb` using Jupyter Notebook or JupyterLab.
3. Execute the notebook cells sequentially.
4. Review the model comparison table and generated plots in the `results/` directory.

## Reproducibility

Random seeds are set to 42 for NumPy, Python's random module, and the GA configuration to improve experiment reproducibility.

## Limitations

- This is an experimental implementation inspired by the referenced research paper.
- The dataset configuration and experimental settings may differ from those used in the original paper.
- The results depend on the selected dataset, preprocessing steps, and optimization parameters.
- The implementation should not be considered an exact reproduction of the original research.

## Reference

Malik, S., Tahir, M., Sardaraz, M., & Alourani, A. (2022).

*A Resource Utilization Prediction Model for Cloud Data Centers Using Evolutionary Algorithms and Machine Learning Techniques.*

Applied Sciences, 12(4), 2160.

https://doi.org/10.3390/app12042160

---

**Note:** This repository is intended for educational and experimental purposes, focusing on CPU resource utilization prediction and evolutionary optimization techniques.
