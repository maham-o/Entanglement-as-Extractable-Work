Quantum Engine Simulation: Witnessing Entanglement via Extractable Work

This Python script simulates and visualizes the performance of a quantum engine. Specifically, it demonstrates how quantum entanglement can be harnessed to extract work ($E_W$) and how environmental thermal noise ($N$) degrades this quantum advantage.

Concept Overview:

In quantum thermodynamics, entanglement can act as a fuel source. However, quantum states are incredibly fragile.

Extractable Work ($E_W$): If $E_W > 0$, it serves as a "witness" that valid quantum entanglement is being successfully exploited to drive the engine.
Thermal Noise ($N$): Represents the temperature of the surrounding environment. Higher noise causes decoherence, destroying the entanglement and reducing the engine's efficiency to zero.

The core relationship modeled is:$$E_W = \max(0, (\text{Entanglement} \times 1.5) - (N \times 2.0))$$

The script performs the following steps:

Defines Entanglement Levels: Generates a continuous spectrum of 100 points ranging from 0 (no entanglement) to 1 (maximum entanglement).

Defines Environmental Noise: Tests the engine across three distinct thermal environments:
Low Noise ($N = 0.05$): A cold, well-isolated ideal quantum environment.
Medium Noise ($N = 0.30$): A moderately disturbed environment.
High Noise ($N = 0.65$): A hot environment hostile to quantum effects.

Simulates Work Extraction: Calculates $E_W$ for each level of entanglement while clamping negative values to 0.0 (as an engine cannot extract negative work).

Visualizes results: Plots a multi-line graph comparing how each noise level impacts work output.

Key Takeaways from the Plot:

    The Quantum Threshold: In noisy environments, the engine requires a "threshold" amount of entanglement before any work can be extracted.

    The Noise Penalty: Under High Noise, the line remains entirely at 0, demonstrating that excessive thermal heat completely destroys the engine's ability to leverage quantum mechanics.

    Ideal Conditions: Low Noise yields the steepest curve, showing that lower temperatures maximize the work extracted per unit of entanglement.
