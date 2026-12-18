# A Numerical Comparison Of Pendulum Periods Between Linear And Nonlinear Models

## Aim
The aim of this project is to analyse how the solutions to the linear and nonlinear ODE models, represented by angular displacement as a function of time, differ and to determine at what value of angular displacement the  period predicted by the nonlinear model deviates from the period predicted by the linear model by approximately 5%

## Introduction
The angular displacement of a simple pendulum, which is a pendulum modelled as an idealised system, can be described using an ordinary differential equation (ODE). In many cases, where we do not require a high level of precision, the small-angle approximation 
$$
\sin(\theta) \approx \theta
$$
is used. This means the ODE that utilises this approximation is linear. It is given below, where t represents time, theta represents angular displacement from the defined equilibrium position, g represents the gravitational field strength, and L represents the length of the pendulum:

$$
\frac{d^2 \theta}{dt^2} + \frac{g}{L}\theta = 0
$$
From this ODE, an equation for the period of oscillation can be derived, however, the derivation relies on the small angle approximation which makes the ODE linear. In the equation below, T represents the period of oscillation, where all other symbols have the usual meanings:
$$
T=2 \pi \sqrt{\frac{L}{g}}
$$

In cases where higher precision is required, the small angle approximation may produce too much of an error for it to be suitable. One of the main areas where this error is significant is in the computation of the period of the pendulum. The nonlinear ODE which does not make use of the small angle approximation is below, where all symbols have the usual meanings:

$$
\frac{d^2 \theta}{dt^2} + \frac{g}{L}\sin(\theta) = 0
$$

## Methodology
The linear and nonlinear ODEs were solved computationally using Python, specifically functions from a library called SciPy. After the solutions were obtained, the resulting data was then handled and manipulated using NumPy, before being visualised using functions from the Matplotlib.pyplot library. The graphs produced were then used to compare the solutions of each ODE. The linear period was calculated analytically, while the period predicted by the nonlinear model was determined numerically by identifying corresponding maxima in the angular displacement for that model.

## Results
The linear model predicts a period of oscillation that does not depend on the initial angular displacement, whereas the nonlinear model predicts an increasing period as the initial angular displacement is increased.

Using the numerical methods outlined in the methodology section, the initial angular displacement at which the nonlinear period exceeds the linear period by 5% was found to be approximately 50.95 degrees.
## Repository Guide

- `README.md` - Overview of the project as a whole

- `requirements.txt` - List outlining all required Python libraries 

- **Code**
  - `nonlinear-pendulum.ipynb` - Jupyter notebook containing computational analysis, theoretical framework, analysis and conclusion


## Running The Project
Install the required Python libraries using:

```bash
pip install -r requirements.txt
```

Open the Jupyter notebook and execute the cells sequentially



