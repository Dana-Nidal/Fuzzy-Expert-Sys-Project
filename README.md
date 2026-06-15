# Fuzzy Expert System for Spare Parts Optimization

**Author:** Dana Nidal  

---

## Project Overview
This project implements a **Fuzzy Expert System** designed to handle inherent uncertainty and fuzziness in real-world infrastructure systems. Traditional rule-based systems rely on rigid "yes or no" logic, which often struggles with ambiguous terms like a *"medium delay"* or *"moderate utilization"*. 

By applying **Fuzzy Logic**, this system allows inputs to simultaneously belong to multiple overlapping categories (via membership functions). It blends diverse input criteria to calculate a robust, adaptive recommendation for **spare parts allocation**.

## How the Expert System Works
The model evaluates three antecedent (input) variables to determine one consequent (output) variable:

### Inputs (Antecedents):
1. **Delay:** Classified as *Low*, *Medium*, or *High*.
2. **Utilization:** Classified as *Low*, *Medium*, or *High*.
3. **Number of Servers:** Classified as *Few*, *Medium*, or *Many*.

### Output (Consequent):
* **Spares Required:** Dynamically computed level recommending how many spare parts to stock.

### Case Examples Evaluated:
* **Case 1 (Clear-cut):** A system with low delay and low utilization clearly implies a need for *few spares*.
* **Case 3 (Blended Uncertainty):** High delay combined with few servers implies *more spares*, but a concurrent medium utilization introduces fuzziness. The fuzzy inference engine blends these conflicting rules smoothly to output a single, realistic recommendation.

## Libraries & Tools Used
The script is written in Python 3 within a Jupyter Notebook environment, utilizing the following core libraries:
* **`scikit-fuzzy` (`skfuzzy`)**: Used for building fuzzy variables, defining membership functions, setting up the rule base, and executing the control system simulation.
* **Matplotlib**: Used for plotting membership functions and visualizing the defuzzified results.
