- What makes deep learning different from other learning approaches?

---

Optimization within Machine Learning
---
- Optimization: finding optimal values
- Optimization is a key procedure in machine learning.
  - We optimize the learning model parameters to achieve the best learning.
  - Best learning is learning that results in computation with the least amount of error.
- In pure optimization,
  - our goal is to minimize some objective function J
  - our optimization method is minimizing J
- In machine learning optimization,
  - our goal is to improve some P
    - where P is a performance measure
  - our optimization method is minimizing J
    - where J is an objective function defined with respect to P

- All machine learning algorithms aim to optimize some performance measure P.
- Each algorithm defines a model and parameters.
  - The model uses the parameters in order to map some input to some output.
  - When optimal values for these parameters are found, the mapping is done best.
    - The performance measure P is at an optimal value.
  - At this point, the model has learnt the input/output mapping.

Recurrent Networks within Machine Learning
---
- A neural network uses non-linearity to learn mappings.
  - Non-linearity forces the objective function of the neural network to become non-convex.
  - We must minimize such an objective function iteratively:
    - using gradient descent to descend the objective function to a minimum value.

- A deep network is a neural network with many hidden layers.
  - It therefore uses the same algorithms as does a neural network to accomplish learning:
    - Feedforward Propagation
    - Back Propagation of error
    - Gradient Descent on parameters

- A recurrent network is a deep network that is layered sequentially:
  - A recurrent network constitutes many neural networks layered sequentially, one after the other.
  - Each network receives an input and computes an output by passing through a hidden layer.
  - Each network passes its parameters onwards to the next network.
    - This network receives another input and uses the same parameters to compute another output.
  - The recurrence lies in re-using the same parameters layer after layer.
  - This gives recurrent networks the ability to learn mappings that depend on some notion of 'sequence' or 'time'.

Optimization within Recurrent Networks
---
- In a neural network:
  - Data about input features is propagated forward from the input nodes to the output nodes.
  - Then the error is calculated and propagated backward from the output nodes to the input nodes.
  - The total gradient of the objective function is computed (the gradient with respect to every parameter in the neural network model)
  - The model parameters are updated such that they move in a direction that minimizes the gradient of the objective function.
    - At this minimum gradient, the error from predictions of our neural network approaches zero.
  - This computation is done for every training example in the training set provided for this neural network.

- In a recurrent network:
  - All layers share the same parameters.
  - Every layer of the network receives an input x_t from a sequence of x_1 -> x_T inputs.
  - Every layer propagates input features forward from the input nodes to the output nodes.
  - Every layer propagates an error back from the output nodes to the input nodes.
  - The total gradient of the objective function is computed:
    - The gradient at every layer is computed with respect to every parameter
  - The model parameters are updated.

Why is this cool

The drawbacks

The solutions