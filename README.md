# Bell-State Circuit Example

A small introductory project exploring quantum circuits with Qiskit. The notebook creates and measures a Bell pair, plots the measurement results, and illustrates how a Hadamard gate transforms a qubit on the Bloch sphere.

## What it demonstrates

- Building a two-qubit circuit with Qiskit
- Applying a Hadamard (`H`) gate and a controlled-X (`CX`) gate
- Measuring the qubits with Qiskit’s `StatevectorSampler`
- Plotting measurement probabilities and counts
- Visualizing the Hadamard transformation from $|0\rangle$ to $|+\rangle$

The ideal Bell state is

$$
\frac{|00\rangle + |11\rangle}{\sqrt{2}}.
$$

When measured, it produces `00` or `11` with equal probability. With a finite number of shots, the counts will usually be close to equal. The sampler uses simulated randomness; this project does not use quantum hardware.

## Requirements

- Python
- [uv](https://docs.astral.sh/uv/)

The project dependencies are managed with `uv`. The notebook uses Qiskit, Matplotlib, `pylatexenc`, and `ipykernel`.
