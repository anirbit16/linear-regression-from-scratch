# Scope
- **Problem Setting**

  - Simple (univariate) linear regression.

  - Modeling the relationship between a single input variable

- **Hypotheis Function**
  - Definition of the linear model:

    $$
    \hat{y} = mx + b
    $$
- **Cost Function**
  - Derivation of the Mean Squared Error (MSE) cost function as a measure of prediction error.

$$
J(m,b) = \frac{1}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)^2
$$

- **Conceptual Focus**
    
    - Why a cost function is required in learning algorithms.
    
    - Interpretation of prediction error.
    
    - Motivation for squaring errors.
    
    - Understanding the role of 𝑚 and 𝑏 as parameters to be optimized.

- **Learning Objective**
  - Build intuition for how linear regression is framed as an optimization problem.
  - Establish a foundation for future topics such as gradient descent and parameter updates.
- **Out of Scope (Current Stage)**
  - Gradient derivation and parameter update rules.
  - Optimization algorithms (gradient descent).
  - Training loops, epochs, or convergence behavior.
  - Vectorized or library-based implementations.
  - Model evaluation, diagnostics, or real-world datasets.









    
