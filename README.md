# Conceptual Study of Qubits

## Overview

This project presents a **conceptual and mathematical study of qubits**, the fundamental unit of quantum information.
The goal is to build a solid theoretical foundation, supported by simple computational experiments using **Qiskit**, without requiring access to real quantum hardware.

The study covers the mathematical formalism of qubits, their geometric interpretation via the Bloch sphere, and the probabilistic nature of quantum measurement.

---

## Objectives

* Understand the qubit as a **state vector in Hilbert space**
* Explore **superposition** and **measurement**
* Visualize qubit states using the **Bloch sphere**
* Apply **probability amplitudes** and the Born rule
* Validate concepts through **quantum circuit simulation**

---

## Theoretical Background

### Qubit as a State Vector

A qubit is represented as a linear combination of basis states:

[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle
]

where:

* ( \alpha, \beta \in \mathbb{C} )
* ( |\alpha|^2 + |\beta|^2 = 1 )

This normalization ensures valid probability outcomes upon measurement.

---

### Bloch Sphere Representation

Any pure qubit state can be parametrized as:

[
|\psi\rangle = \cos(\theta/2)|0\rangle + e^{i\phi}\sin(\theta/2)|1\rangle
]

where:

* ( \theta \in [0, \pi] )
* ( \phi \in [0, 2\pi] )

The Bloch sphere maps the two-dimensional Hilbert space into a three-dimensional geometric representation, making qubit states more intuitive to visualize.

---

### Superposition

A qubit can exist in multiple states simultaneously.
For example:

[
|+\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}
]

This state represents an equal superposition of |0⟩ and |1⟩.

---

### Measurement and Probability

Quantum measurement follows the **Born rule**:

[
P(|0\rangle) = |\langle 0|\psi\rangle|^2 = |\alpha|^2
]

[
P(|1\rangle) = |\langle 1|\psi\rangle|^2 = |\beta|^2
]

Measurement collapses the qubit into one of the basis states, with probabilities determined by the squared amplitudes.

---

## Computational Validation

To reinforce the theoretical concepts, this project includes a **Jupyter Notebook** using **Qiskit**, where:

* Quantum circuits are constructed
* Superposition is created using Hadamard gates
* Entangled Bell states are generated
* Measurement results are visualized using histograms

All simulations are performed on classical hardware using quantum simulators.

---

## Tools & Technologies

* **Python**
* **Qiskit**
* **Jupyter Notebook**
* **Quantum Circuit Simulators**

---

## Project Structure

```
├── Atividade_01.ipynb   # Conceptual explanations + Qiskit simulations
├── README.md            # Project documentation
```

---

