# Enhancing Solar Irradiance Predictions Using Optimized WRF-Solar Models with Machine Learning Techniques

## 📋 Project Overview

This research project presents an in-depth exploration of advanced machine learning techniques to optimize the Weather Research and Forecasting (WRF) model, particularly the WRF-Solar version, for improved accuracy in solar irradiance predictions. By integrating Bayesian Optimization, Double Deep Q-Network (D3QN), and Stochastic Approximation methods, we significantly refined the tuning of model parameters `beta_con` and `vdis` to enhance solar irradiance forecasting capabilities.

## 🎯 Objectives

- **Primary Goal**: Improve the accuracy of solar irradiance predictions using optimized WRF-Solar models
- **Methodology**: Apply machine learning techniques (Bayesian Optimization, D3QN, Stochastic Approximation) to optimize WRF-Solar model parameters
- **Application**: Enable real-time parameter tuning for dynamic environmental scenarios in renewable energy management

## 🔬 Research Focus

In the domain of renewable energy management, accurate predictions of solar irradiance are paramount. The WRF model, enhanced by the WRF-Solar extension, offers detailed solar irradiance outputs under varying atmospheric conditions. However, the model's accuracy is often hindered by the dynamic nature of environmental factors such as:

- Aerosol distributions
- Cloud cover variations
- Rapidly changing atmospheric conditions

This research addresses these challenges by introducing a novel application of machine learning algorithms to optimize the WRF-Solar model.

## 🛠️ Technologies & Methods

### Machine Learning Techniques

1. **Bayesian Optimization**
   - Efficient hyperparameter tuning
   - Probabilistic model-based optimization

2. **Double Deep Q-Network (D3QN)**
   - Reinforcement learning approach
   - Adaptive parameter optimization

3. **Stochastic Approximation**
   - Gradient-based optimization
   - Real-time parameter adjustment

### Model Parameters Optimized

- `beta_con`: Condensation rate constant (microphysics of cloud formation)
- `vdis`: Relative dispersion (controls how radiation is diffused and scattered by aerosols and cloud particles)

### Computational Approach

- **Computational Steering**: Real-time parameter tuning
- **Dynamic Adaptation**: Responding to rapidly changing atmospheric conditions

## 📊 Results

Our rigorous evaluation demonstrates:

- **Substantial reduction in Mean Squared Error (MSE)** compared to traditional methods
- **Improved prediction accuracy** for solar irradiance forecasts
- **Feasibility** of these methods in real-time applications for dynamic environmental scenarios
- **Enhanced precision** of renewable energy forecasts, crucial for efficient energy management and planning

## 👥 Authors

- **Sohaib Chachar** - sc2476@njit.edu
- **Moiez Qamar** - mq56@njit.edu
- **Prapti Kansagra** - pkk7@njit.edu
- **Harshita Panchal** - hp43@njit.edu

**Institution**: Department of Data Science, New Jersey Institute of Technology, Newark, NJ 07102, USA

## 🔗 Repository

The implementation details and source code for this research can be accessed at:
**https://github.com/moqm25/CapstoneII/**

## 📚 Key Contributions

1. **Methodological Framework**: Advances the framework for solar prediction using machine learning
2. **Comparative Analysis**: Provides comparative analysis of optimization techniques in enhancing model performance
3. **Real-time Application**: Demonstrates feasibility of computational steering for real-time parameter tuning
4. **Renewable Energy**: Contributes to ongoing efforts in enhancing precision of renewable energy forecasts

## 🎓 Academic Context

This project is part of **CAPSTONE II** at the New Jersey Institute of Technology, focusing on the intersection of:
- Weather modeling and forecasting
- Machine learning and optimization
- Renewable energy management
- Environmental modeling

## 📈 Impact

This study contributes to:
- **Efficient Energy Management**: Improved solar irradiance predictions enable better energy planning
- **Renewable Energy Integration**: Enhanced forecasting supports grid integration of solar power
- **Environmental Modeling**: Demonstrates the potential of computational steering and reinforcement learning in environmental applications

## 🔄 Future Work

Potential areas for future research:
- Extension to other weather parameters
- Integration with additional ML techniques
- Real-world deployment and validation
- Scalability improvements for larger datasets


## 🙏 Acknowledgments

We acknowledge the Department of Data Science at NJIT for supporting this research.

---

**Note**: This README is based on the research paper. For detailed methodology, experimental setup, and complete results, please refer to the full research paper and source code in the repository.

