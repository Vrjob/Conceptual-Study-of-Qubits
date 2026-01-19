
---

# Conceptual Study of Qubits

## Overview

This project presents a **conceptual study of qubits**, the fundamental unit of quantum information.
Its main goal is to build a clear and structured theoretical foundation, supported by simple computational experiments using **Qiskit**, without requiring access to real quantum hardware.

The study explores how qubits are mathematically described, how they can be visualized geometrically using the Bloch sphere, and how measurement introduces probabilistic behavior in quantum systems.

---

## Objectives

* Understand the qubit as an abstract **state representation** in quantum mechanics
* Explore the principles of **superposition** and **measurement**
* Visualize qubit states through the **Bloch sphere**
* Interpret measurement outcomes using **quantum probability**
* Validate theoretical concepts using **quantum circuit simulations**

---

## Theoretical Background

### Qubit as a State Representation

A qubit is the basic unit of quantum information and represents the state of a quantum system.
Unlike a classical bit, which can only be in one of two definite states, a qubit can be described as a combination of multiple states at the same time.

This representation is defined in an abstract mathematical space and must satisfy normalization conditions to ensure that measurement outcomes correspond to valid probabilities.

---

### Bloch Sphere Representation

The Bloch sphere is a geometric model used to represent the state of a single qubit.
In this model, each possible pure qubit state corresponds to a point on the surface of a sphere.

This representation transforms an abstract mathematical description into a visual and intuitive framework, making it easier to understand how qubit states change under quantum operations and measurements.

---

### Superposition

Superposition is a fundamental principle of quantum mechanics in which a qubit can exist in multiple states simultaneously.
Rather than being strictly in one state or another, the qubit maintains a combination of possibilities until a measurement is performed.

This property is what allows quantum systems to process information in ways that differ fundamentally from classical systems.

---

### Measurement and Probability

Measurement in quantum mechanics plays a unique role: it not only reveals information about the system but also alters its state.
When a qubit is measured, it collapses into one of its possible basis states.

The outcome of a measurement is not deterministic. Instead, each possible result occurs with a probability determined by the qubit’s state prior to measurement. This probabilistic behavior is a core aspect of quantum theory.

---

## Computational Validation

To reinforce the theoretical concepts, this project includes a **Jupyter Notebook** implemented with **Qiskit**, where:

* Quantum circuits are constructed programmatically
* Superposition is created using quantum gates
* Entangled states are generated and analyzed
* Measurement results are visualized through histograms

All experiments are executed using quantum simulators running on classical hardware.

---

## Tools & Technologies

* **Python**
* **Qiskit**
* **Jupyter Notebook**
* **Quantum Circuit Simulators**

---

## Project Structure

```
├── Atividade_01.ipynb   # Conceptual explanations and Qiskit simulations
├── README.md            # Project documentation
```

---
