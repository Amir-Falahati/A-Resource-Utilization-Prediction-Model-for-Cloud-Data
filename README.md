# CPU Usage Prediction in Cloud Data Centers Using FLGAPSONN

## 1. Introduction

Cloud computing has become an essential part of modern information technology, providing scalable computing resources and services to users and organizations. Cloud data centers contain large numbers of physical servers and virtual machines that handle different workloads and applications. These systems continuously consume computational resources such as CPU and memory.

Efficient resource management is one of the major challenges in cloud computing. Insufficient resource allocation can lead to performance degradation, processing delays, and service interruptions. On the other hand, excessive resource allocation can result in inefficient hardware utilization and increased operational costs.

One way to address these challenges is to predict future resource utilization based on historical usage patterns. Accurate CPU usage prediction can help cloud administrators and resource management systems make better allocation decisions, improve workload scheduling, and maintain system performance.

This project focuses on predicting CPU utilization in cloud data centers using neural networks and evolutionary optimization algorithms. The main approach is based on a Functional Link Neural Network (FLNN), combined with Genetic Algorithm (GA) and Particle Swarm Optimization (PSO) techniques.

## 2. Project Overview

The primary objective of this project is to investigate and compare different optimization strategies for improving CPU utilization prediction.

Traditional neural networks often use hidden layers to learn nonlinear relationships between input and output variables. However, a Functional Link Neural Network follows a different approach. Instead of using multiple hidden layers, it expands the original input features through mathematical transformations, allowing the model to capture nonlinear relationships.

Although feature expansion provides the model with additional learning capabilities, selecting appropriate network weights and bias values is still an important challenge.

To address this problem, evolutionary optimization algorithms are used to search for suitable model parameters. These algorithms explore different combinations of weights and attempt to minimize prediction errors.

The project implements four different approaches and evaluates their prediction performance under the same experimental conditions.

## 3. Implemented Models

### 3.1. FLNN – Functional Link Neural Network

FLNN is the fundamental prediction model used in this project.

The model receives historical resource utilization measurements as input and applies mathematical transformations to expand the input feature space.

These transformations include:

- Original input values
- Sine transformation
- Cosine transformation
- Squared values

The expanded features are then combined with trainable weights and a bias term to generate CPU utilization predictions.

The Least Squares method is used to estimate the model parameters in this approach.

### 3.2. FLGANN – Functional Link Neural Network with Genetic Algorithm

In this approach, a Genetic Algorithm is used to optimize the weights and bias of the FLNN model.

GA is an evolutionary optimization technique inspired by natural selection and biological evolution.

It works with a population of candidate solutions called chromosomes. Each chromosome represents a possible set of network parameters.

During the optimization process, the algorithm applies operations such as:

- Selection
- Crossover
- Mutation

These operations generate new candidate solutions over multiple generations. The fitness function evaluates each solution based on its prediction error.

The objective is to find a set of parameters that minimizes the FLNN prediction error.

### 3.3. FLPSONN – Functional Link Neural Network with Particle Swarm Optimization

This approach uses Particle Swarm Optimization to find suitable FLNN parameters.

PSO is a population-based optimization algorithm inspired by the collective behavior of groups of organisms, such as birds or fish.

In PSO, each particle represents a candidate solution containing the network weights and bias.

Particles move through the search space by updating their positions and velocities based on their own best-known solutions and the best solution found by the entire swarm.

The algorithm continues updating the particles until the maximum number of iterations is reached or another stopping condition is satisfied.

### 3.4. FLGAPSONN – Hybrid Genetic Algorithm and Particle Swarm Optimization

FLGAPSONN is the hybrid approach investigated in this project.

It combines the search capabilities of Genetic Algorithm and Particle Swarm Optimization.

The optimization process consists of two main stages:

1. **Genetic Algorithm:** GA explores the search space and generates a population of candidate FLNN parameters.
2. **Particle Swarm Optimization:** The final population obtained from GA is used to initialize the PSO particles.

PSO then continues the optimization process using the solutions generated by GA as its initial search positions.

The purpose of this hybrid strategy is to combine the evolutionary search mechanism of GA with the population-based optimization capabilities of PSO.

## 4. Dataset

This project uses a pre-aggregated dataset named `instance_usage_grouped_300_seconds_month.csv`.

The dataset contains resource utilization measurements grouped into 300-second intervals, with the following features:

- `avg_cpu`: Average CPU utilization
- `avg_mem`: Average memory utilization
- `avg_assigned_mem`: Average assigned memory
- `avg_cycles_per_instruction`: Average cycles per instruction

The dataset contains 8,064 records and 4 columns. The target variable is `avg_cpu`, which is predicted using the other three features.

The dataset was obtained from an external source. Its original source and distribution license could not be verified. Therefore, the dataset is not included in this repository.
## 5. Data Preprocessing

Before training the prediction models, the dataset goes through several preprocessing steps.

### Data Inspection

The dataset is examined to understand its structure, feature types, missing values, and duplicate records.

### Feature Selection

The relevant resource utilization variables are selected as model inputs, while average CPU utilization is selected as the prediction target.

### Data Splitting

The dataset is divided into three subsets:

- Training set: 70%
- Validation set: 15%
- Testing set: 15%

The split preserves the original row order.

### Feature Normalization

Min-Max normalization is applied to the input and target variables.

The scalers are fitted using only the training data to prevent data leakage from the validation and testing sets.

### Feature Expansion

The FLNN model uses mathematical transformations to expand the original input features.

This process provides additional representations of the input variables and allows the network to model nonlinear relationships.

## 6. Model Training and Optimization

After preprocessing and feature expansion, the models are trained using their corresponding optimization techniques.

For the evolutionary approaches, candidate solutions represent the weights and bias of the FLNN model.

A fitness function evaluates the quality of each candidate solution based on its prediction error.

The optimization algorithms attempt to identify parameter combinations that produce lower prediction errors.

The validation set is used to examine model performance during development, while the test set is reserved for final evaluation.

## 7. Performance Evaluation

To compare the prediction approaches, several regression evaluation metrics are used.

**Mean Absolute Error (MAE)**

MAE measures the average absolute difference between actual CPU utilization and predicted values. Lower values indicate more accurate predictions.

**Root Mean Squared Error (RMSE)**

RMSE measures the square root of the average squared prediction errors. It gives greater importance to larger prediction errors.

**R² Score**

R² measures how well the model explains the variation in the actual CPU utilization values. Higher values generally indicate better predictive performance.

The evaluation results can be used to compare the effectiveness of the different optimization strategies.

## 8. Project Objectives

The main objectives of this project are:

- To implement a Functional Link Neural Network for CPU utilization prediction.
- To investigate the use of Genetic Algorithm for optimizing neural network parameters.
- To apply Particle Swarm Optimization to the FLNN model.
- To investigate a hybrid GA-PSO optimization strategy.
- To compare the prediction performance of the implemented approaches.
- To evaluate the effectiveness of evolutionary optimization techniques in resource utilization prediction.

## 9. Technologies and Libraries

The project is implemented in Python using the following libraries:

- **Python:** Main programming language.
- **NumPy:** Numerical computations and matrix operations.
- **Pandas:** Dataset loading and preprocessing.
- **Matplotlib:** Data visualization and result analysis.
- **Scikit-learn:** Data normalization and evaluation metrics.
- **PyGAD:** Genetic Algorithm implementation.
- **PySwarms:** Particle Swarm Optimization implementation.
- **Jupyter Notebook:** Interactive development and experimentation.

## 10. Research Reference

This project is inspired by the following research paper:

Malik, S., Tahir, M., Sardaraz, M., & Alourani, A. (2022).

*A Resource Utilization Prediction Model for Cloud Data Centers Using Evolutionary Algorithms and Machine Learning Techniques.*

Applied Sciences, 12(4), 2160.

https://doi.org/10.3390/app12042160

## 11. Disclaimer

This repository contains an experimental implementation inspired by the referenced research paper. The implementation, dataset configuration, preprocessing procedures, and experimental parameters may differ from those used in the original research.

The project is intended for educational and research purposes, with a focus on understanding neural networks, evolutionary optimization, and resource utilization prediction in cloud computing environments.
## Author

**Amir Falahati**

Created and developed by Amir Falahati as an educational and research project focused on machine learning, neural networks, and evolutionary optimization techniques.

- GitHub: [@Amir-Falahati](https://github.com/Amir-Falahati)
- Project: CPU Usage Prediction in Cloud Data Centers Using FLGAPSONN

© 2026 Amir Falahati. All rights reserved.
