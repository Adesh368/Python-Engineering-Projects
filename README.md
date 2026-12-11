# Python Engineering Projects

**Python-based engineering calculations, mathematical modelling, numerical methods, dynamic process simulation, and control systems.**

Welcome to my Python Engineering Projects repository!

This repository documents my journey into scientific computing and engineering programming, with a particular focus on applying Python to solve Chemical Engineering problems.

As a Chemical Engineering graduate, I am developing my programming skills to bridge the gap between fundamental engineering principles, mathematical modelling, numerical computation, and practical process engineering applications.

The projects in this repository demonstrate how Python can be used to translate engineering equations into computational models, simulate dynamic systems, visualize process behaviour, and interpret engineering results.

---

## Table of Contents

1. [Repository Objectives](#repository-objectives)
2. [Technologies and Libraries](#technologies-and-libraries)
3. [Project Structure](#project-structure)
4. [Projects](#projects)
5. [Featured Project: Dynamic Mixing Tank Simulation](#featured-project-dynamic-mixing-tank-simulation)
6. [Mathematical Model](#mathematical-model)
7. [Simulation Results](#simulation-results)
8. [Installation and Setup](#installation-and-setup)
9. [How to Run the Projects](#how-to-run-the-projects)
10. [Skills Being Developed](#skills-being-developed)
11. [Future Projects and Learning Roadmap](#future-projects-and-learning-roadmap)
12. [Contributions and Feedback](#contributions-and-feedback)
13. [Author](#author)

---

## Repository Objectives

The primary objectives of this repository are to:

- Develop practical Python programming skills for engineering applications.
- Apply differential equations to model dynamic engineering systems.
- Understand and implement numerical methods for solving mathematical problems.
- Develop physics-based models using mass and energy balance principles.
- Simulate the dynamic behaviour of chemical processes.
- Apply numerical integration techniques to engineering problems.
- Visualize engineering data and simulation results.
- Develop a foundation in process control, including PID controllers.
- Explore computational tools for environmental, chemical, and process engineering.

My approach is to understand the underlying engineering and mathematical principles before implementing them computationally.

---

## Technologies and Libraries

The projects primarily use Python and its scientific computing ecosystem.

| Technology | Application |
|---|---|
| Python | General-purpose programming and engineering computation |
| JupyterLab | Interactive coding, documentation, and simulation |
| NumPy | Numerical calculations and array manipulation |
| SciPy | Numerical integration and scientific computing |
| Matplotlib | Data visualization and plotting |
| Pandas | Data manipulation and analysis |
| Git | Version control |
| GitHub | Project hosting and documentation |

### Development Environment

- Operating System: Windows
- Python Distribution: Anaconda
- IDE/Environment: JupyterLab
- Version Control: Git and GitHub

---

## Project Structure

The repository is organized to accommodate different engineering topics and future projects.

```text
Python-Engineering-Projects/
│
├── README.md
│
├── Differential Equations/
│   ├── Odestatevar.ipynb
│   ├── Ode2statevar.ipynb
│   └── mixer_results.csv
│
├── Process Control/
│   └── (Future PID controller projects)
│
├── Numerical Methods/
│   └── (Future numerical computation projects)
│
└── Data Analysis/
    └── (Future engineering data analysis projects)
```

*Note: The structure above is the intended organization. It may evolve as additional projects are developed.*

---

## Projects

### 1. Dynamic Mixing Tank Simulation

**Category:** Differential Equations / Chemical Process Modelling

**Notebook:** `Odestatevar.ipynb`

This project involves developing a dynamic mathematical model of a continuous stirred-tank mixing system.

The model describes the variation of two state variables with time:

- Concentration of component A inside the tank.
- Temperature of the tank contents.

The governing equations are derived from fundamental engineering principles:

- Species mass balance.
- Energy balance.

The resulting ordinary differential equations are solved numerically using SciPy's `odeint` function.

**Key concepts:**
- Dynamic modelling.
- Differential equations.
- Initial conditions.
- State variables.
- Numerical integration.
- Process response analysis.
- Data visualization.

**Libraries:** NumPy, SciPy, Matplotlib.

---

## Featured Project: Dynamic Mixing Tank Simulation

### Problem Description

Consider a perfectly mixed continuous stirred-tank system with constant volume and equal inlet and outlet volumetric flow rates.

The objective is to investigate how the concentration and temperature inside the tank respond to changes in the feed conditions.

### System Parameters

| Parameter | Symbol | Value | Unit |
|---|---|---:|---|
| Tank volume | V | 100 | m³ |
| Volumetric flow rate | q | 100 | m³/hr |
| Initial concentration | Ca₀ | 0 | mol/m³ |
| Initial temperature | T₀ | 350 | K |
| Feed concentration | Caf | 1 | mol/m³ |
| Feed temperature | Tf | 300 | K |
| Simulation duration | t | 10 | hr |

### Mathematical Model

**1. Species Mass Balance**

For a perfectly mixed tank with constant volume:

Accumulation = Input − Output

\[
V\frac{dC_A}{dt}=qC_{Af}-qC_A
\]

Dividing through by the tank volume:

\[
\boxed{\frac{dC_A}{dt}=\frac{q}{V}(C_{Af}-C_A)}
\]

Where:

- \(C_A\) = Concentration inside the tank.
- \(C_{Af}\) = Feed concentration.
- \(q\) = Volumetric flow rate.
- \(V\) = Tank volume.

**2. Energy Balance**

Assuming constant density and heat capacity, negligible heat losses, and equal inlet and outlet flow rates:

\[
\rho VC_p\frac{dT}{dt}
=
\rho q C_p(T_f-T)
\]

Simplifying:

\[
\boxed{\frac{dT}{dt}=\frac{q}{V}(T_f-T)}
\]

Where:

- \(T\) = Tank temperature.
- \(T_f\) = Feed temperature.
- \(\rho\) = Fluid density.
- \(C_p\) = Specific heat capacity.

### Numerical Solution Using Python

The differential equations are solved simultaneously using SciPy's numerical integration function.

```python
# Import NumPy for mathematical calculations and arrays
import numpy as np

# Import Matplotlib for plotting graphs
import matplotlib.pyplot as plt

# Import odeint for solving differential equations
from scipy.integrate import odeint


# Define the mixing tank model containing two differential equations
def mixer(x, t, Tf, Caf):

    # Extract the current concentration from the state array
    Ca = x[0]

    # Extract the current temperature from the state array
    T = x[1]

    # Define the volumetric flow rate in m^3/hr
    q = 100

    # Define the constant tank volume in m^3
    V = 100

    # Calculate the concentration derivative using the species balance
    dCadt = (q / V) * (Caf - Ca)

    # Calculate the temperature derivative using the energy balance
    dTdt = (q / V) * (Tf - T)

    # Return both derivatives in the same order as the state variables
    return [dCadt, dTdt]


# Define the initial concentration inside the tank in mol/m^3
Ca0 = 0.0

# Define the initial tank temperature in Kelvin
T0 = 350.0

# Combine the initial concentration and temperature into one array
x0 = [Ca0, T0]

# Define the new feed temperature after the step change in Kelvin
Tf = 300.0

# Define the feed concentration in mol/m^3
Caf = 1.0

# Generate 100 equally spaced time points between zero and ten hours
t = np.linspace(0, 10, 100)

# Solve both differential equations numerically
results = odeint(mixer, x0, t, args=(Tf, Caf))

# Extract all concentration values from the first column
Ca = results[:, 0]

# Extract all temperature values from the second column
T = results[:, 1]

# Combine time, concentration, and temperature into columns
data = np.column_stack((t, Ca, T))

# Save the simulation results to a CSV-style text file
np.savetxt(
    'mixer_results.csv',
    data,
    delimiter=',',
    header='Time(hr),Concentration(mol/m3),Temperature(K)',
    comments=''
)

# Create a figure for the concentration graph
plt.figure(figsize=(8, 5))

# Plot concentration against time
plt.plot(t, Ca, 'r-', linewidth=2, label='Concentration of A')

# Label the horizontal axis
plt.xlabel('Time (hr)')

# Label the vertical axis
plt.ylabel('Concentration (mol/m³)')

# Add the graph title
plt.title('Dynamic Concentration Response')

# Display the legend
plt.legend()

# Add grid lines
plt.grid(True)

# Display the concentration graph
plt.show()

# Create a figure for the temperature graph
plt.figure(figsize=(8, 5))

# Plot temperature against time
plt.plot(t, T, 'b-', linewidth=2, label='Tank Temperature')

# Label the horizontal axis
plt.xlabel('Time (hr)')

# Label the vertical axis
plt.ylabel('Temperature (K)')

# Add the graph title
plt.title('Dynamic Temperature Response')

# Display the legend
plt.legend()

# Add grid lines
plt.grid(True)

# Display the temperature graph
plt.show()
```

---

## Simulation Results

The simulation produces two graphical responses.

**Concentration Response**

The concentration inside the tank increases from its initial value of 0 mol/m³ and gradually approaches the feed concentration of 1 mol/m³.

**Temperature Response**

The tank temperature decreases from its initial value of 350 K and gradually approaches the feed temperature of 300 K.

Both responses exhibit first-order dynamic behaviour because the governing equations have the same time constant:

\[
\tau=\frac{V}{q}=\frac{100}{100}=1\text{ hour}
\]

The system approaches approximately 63.2% of the total change after one time constant.

These results demonstrate how differential equations can describe the transient behaviour of chemical engineering processes.

---

## Installation and Setup

To run the projects locally, install Python or Anaconda.

### 1. Install Anaconda

Download Anaconda from:

https://www.anaconda.com/download

Anaconda provides Python, JupyterLab, and several scientific computing packages.

### 2. Clone the Repository

Open Command Prompt or Anaconda Prompt:

```bash
git clone https://github.com/Adesh368/Python-Engineering-Projects.git
```

Navigate into the repository:

```bash
cd Python-Engineering-Projects
```

### 3. Install Required Libraries

```bash
pip install numpy scipy matplotlib pandas jupyterlab
```

### 4. Launch JupyterLab

```bash
jupyter lab
```

Open the relevant notebook and execute the cells.

---

## How to Run the Projects

1. Clone or download the repository.
2. Install the required Python libraries.
3. Launch JupyterLab.
4. Navigate to the relevant project folder.
5. Open the `.ipynb` notebook.
6. Execute the notebook cells sequentially.
7. Examine the generated graphs and simulation results.

---

## Skills Being Developed

This repository is part of my continuous learning and professional development in computational engineering.

The technical areas include:

- Python programming.
- Scientific computing.
- Differential equations.
- Numerical integration.
- Mathematical modelling.
- Mass and energy balances.
- Dynamic process simulation.
- Data visualization.
- Process dynamics and control.
- Engineering problem-solving.
- Version control with Git and GitHub.

---

## Future Projects and Learning Roadmap

The repository will continue to expand as I explore more advanced applications of Python in Chemical Engineering.

| No. | Project | Main Concepts | Status |
|---|---|---|---|
| 1 | Dynamic Mixing Tank Simulation | Mass balance, energy balance, ODEs | Completed |
| 2 | Two-State Variable Dynamic Modelling | Coupled differential equations | In progress |
| 3 | PID Controller Simulation | Feedback control, P, I, D actions | Planned |
| 4 | First-Order and Second-Order Systems | Process dynamics and response | Planned |
| 5 | Numerical Solution of ODEs | Euler and Runge-Kutta methods | Planned |
| 6 | CSTR Dynamic Modelling | Reaction engineering and kinetics | Planned |
| 7 | Heat Exchanger Simulation | Energy balances and heat transfer | Planned |
| 8 | Wastewater Treatment Data Analysis | Data processing and visualization | Planned |
| 9 | Process Optimization | Numerical optimization | Planned |
| 10 | Engineering Data Visualization | Pandas and Matplotlib | Planned |

---

## Contributions and Feedback

This repository is primarily a personal learning and engineering development project.

Suggestions, constructive feedback, and discussions about mathematical modelling, Python programming, numerical methods, and Chemical Engineering applications are welcome.

If you identify an error or have an idea for improving a model, feel free to open an issue or submit a pull request.

---

## Author

**Musa Taofik Adeshola**

Chemical Engineering Graduate | Aspiring Computational and Process Engineer

**Areas of Interest:**
- Chemical Process Modelling and Simulation
- Process Dynamics and Control
- Scientific Computing
- Environmental Engineering
- Wastewater Treatment and Pollution Control
- Numerical Methods and Engineering Optimization

**Connect with me:**

- GitHub: https://github.com/Adesh368
- LinkedIn: https://www.linkedin.com/in/musataofik

---

*This repository is a continuous record of my learning, experimentation, and application of Python to engineering problems. More projects and improvements will be added as I progress.*

**Learning. Modelling. Simulating. Engineering.**
