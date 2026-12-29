Place-Value Scaling, Infinitesimal Limits, and Fractional-Order Calculus in AI

This repository contains the standalone Python 3 experimental suite accompanying the paper "Place-Value Scaling, Infinitesimal Limits, and Fractional-Order Calculus in Artificial Intelligence".

Overview of the Four Modules

• Module 1 (run_radix_and_digit_scaling): Computes sequential radix shifts (\(\text{Value}(m, k, d) = \frac{d}{10^{m+k}}\)) and single-digit place-value scaling (\(0.a = 0.1 \times a\)).
• Module 2 (run_quantized_neural_network): Trains a single-neuron regression model using RMSProp with epsilon stabilization (\(\epsilon = 10^{-8}\)) and compresses the learned weights into integers using a \(0.001\) scale factor.
• Module 3 (run_underflow_simulation): Simulates vanishing gradients and IEEE 754 floating-point underflow to 0.0 across deep network layers.
• Module 4 (run_fractional_ai): Evaluates Riemann–Liouville fractional derivatives (\(\frac{d^{1/2}}{dx^{1/2}}x^2\)), infinite-order polynomial differentiation collapse, and fractional-order gradient descent (\(\alpha = 0.5\)).

Requirements

• Python 3.6 or higher (uses only the built-in math module—no external libraries required).

How to Run

1. Clone the repository or download the Python script (e.g., experiments.py):bash
git clone https://github.com/yourusername/place-value-fractional-ai.git
cd place-value-fractional-ai
Use code with caution.
2. Run the script in your terminal or Google Colab:bash
python experiments.py
Use code with caution.

Citation

If you use this code or reference the paper, please cite:
[Bhavya Sinha]. (2026). Place-Value Scaling, Infinitesimal Limits, and Fractional-Order Calculus in Artificial Intelligence. Zenodo.
