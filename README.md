# SNN Local Learning Benchmark: STDP Features vs Surrogate Gradients

Question
How do spiking neural networks trained with fully supervised surrogate gradients compare to SNNs that learn representations with local STDP and train only a supervised readout, in terms of accuracy, spike efficiency, and robustness?

Methods:
- Dataset: Fashion-MNIST
- Encoding input into spikes using rate/Poisson Coding across T timesteps.
- Compared:
  - ANN baseline (standard backprop)
  - SNN trained end-to-end with surrogate gradients
  - SNN feature layer trained with pair-based STDP; features frozen; linear readout trained supervised
- Local learning rule (pair-based STDP); trace-based pre/post updates with weight clipping.

Metrics:
- Classification accuracy (test)
- Spikes per sample (efficiency proxy)
- Robustness to input noise (σ grid)
- Results averaged across 3 random seeds

Results:

Discussion:

Next Steps:
