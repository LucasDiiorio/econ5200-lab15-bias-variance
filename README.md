# econ5200-lab15-bias-variance
Bias, Variance and an Unbiased Cross-Validation Score

Objective

I examined how model complexity and model selection bias affect prediction error and how nested cross-validation provides a more reliable estimate of model performance.

Methodology

I cross-validated polynomials of degrees 1 through 12 using 80 simulated observations and selected the degree with the lowest mean squared error.

I evaluated the selected model on 20,000 independent observations to measure its true prediction error.

I compared model selection bias across searches of 2, 4, 8, and 12 candidates.

I used nested cross-validation to separate model selection from performance evaluation.

I decomposed expected prediction error into squared bias, variance, and irreducible noise using 200 simulated datasets.

I wrote a general k-fold cross-validation function for scikit-learn models.

I used the model_selection.py module to select a polynomial degree and report its nested cross-validation score.

Key Findings

I selected degree 5, which had a reported CV error of 0.1853 but a true prediction error of 0.2330, resulting in optimism of 0.0477.

Nested cross-validation estimated an error of 0.1910, reducing selection-induced optimism.

The irreducible noise floor was 0.2025, meaning the original reported CV error was unrealistically low as an estimate of expected prediction error.

Degree 5 achieved the lowest expected prediction error among the degrees evaluated at 0.2291.

Degree 1 suffered from underfitting, with squared bias of 0.4883, while degree 12 suffered from overfitting, with variance of 0.8435.

I learned that nested cross-validation addresses model selection bias but cannot eliminate sampling variability.
