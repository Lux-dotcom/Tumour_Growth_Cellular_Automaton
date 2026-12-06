# Tumour Growth Cellular Automaton

This project investigates how complex tumour growth dynamics can emerge from simple local interactions between cells. The approach is based on a progressive extension of Conway's Game of Life, moving from an abstract cellular automaton to a simplified biological tissue model and finally to a comparison with continuous differential equations.

The project is divided into two Jupyter notebooks.

---

# Tissue.ipynb

This notebook contains the development of the model from its simplest form up to the comparison with a macroscopic logistic growth model.

## Step 1 – Conway's Game of Life

Implementation of the classical Game of Life.

### Objectives
- Implement Conway's rules.
- Validate the simulation.

### Methods
- Cellular automata.
- Neighbour counting.
- Grid-based simulations.

### Validation
- Still lifes.
- Oscillators.
- Gliders.

---

## Step 2 – Statistical Analysis

Study of global observables instead of individual cells.

### Objectives
- Measure the evolution of the population.
- Investigate convergence towards a stationary regime.

### Methods
- Number of living cells:
  
  N(t)

- Cell density:
  
  ρ(t)

- Multiple initial densities.
- Convergence analysis.

---

## Step 3 – Biological Tissue Model

Reinterpretation of the Game of Life as a biological tissue.

### Cell States

- 0 : Empty space
- 1 : Healthy cell
- 2 : Tumour cell

### Objectives
- Build a simplified tissue environment.
- Introduce a small tumour nucleus.

---

## Step 4 – Differential Proliferation

Healthy and tumour cells receive different growth rates.

### Objectives
- Reproduce the proliferative advantage of tumour cells.

### Methods
- Healthy division probability:
  
  p_h

- Tumour division probability:
  
  p_t

with

p_t > p_h

---

## Step 5 – Competition Between Healthy and Tumour Cells

Introduction of tumour invasion.

### Objectives
- Model direct competition between populations.

### Methods
- Healthy-to-tumour conversion.
- Conversion threshold based on tumour neighbours.
- Conversion probability:

  p_convert

### Parameter Study
Several values of:
- threshold,
- p_convert

were tested.

Final parameters:

- Threshold = 3
- p_convert = 0.25

---

## Step 6 – Comparison with a Logistic Growth Model

Transition from a microscopic description to a macroscopic model.

### Research Question

Can the tumour growth emerging from local interactions be described by a simple differential equation?

### Methods

Extraction of:

T(t)

from the cellular automaton.

Logistic model:

dT/dt = r T (1 - T/K)

Parameter estimation:
- Growth rate r
- Carrying capacity K

Numerical integration:
- Euler method
- Fourth-order Runge-Kutta (RK4)

### Outcome

Comparison between:
- Cellular automaton
- Logistic fit
- Euler solution
- RK4 solution

---

# Tissue2.ipynb

This notebook contains the final stages of the project: therapeutic intervention and robustness analysis.

---

## Step 7 – Therapeutic Treatment

Introduction of tumour cell elimination.

### Research Questions

- Can therapy stop tumour invasion?
- Is there a critical treatment intensity?
- Under what conditions does the tumour disappear?

### Methods

A tumour cell may die with probability:

p_kill

Different values of p_kill are tested and compared.

### Observables

- Tumour population T(t)
- Healthy population H(t)
- Final tissue state

---

## Step 8 – Robustness and Sensitivity Analysis

Evaluation of the reliability and limitations of the model.

### Step 8.1 – Effect of Initial Tumour Position

### Research Question

Does the position of the tumour affect long-term dynamics?

### Methods

Simulations starting from:
- Centre
- Corner
- Edge

Results compared using boxplots.

---

## Step 8.2 – Effect of Initial Tumour Size

### Research Question

Does a larger initial tumour have a lasting competitive advantage?

### Methods

Different initial tumour cluster sizes are tested while keeping all other parameters fixed.

Results are compared using boxplots.

---