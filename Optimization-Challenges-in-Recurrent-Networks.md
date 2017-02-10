Vanishing and Exploding Gradients
---
- To compute the gradient of the objective function in a recurrent network:
  - the total gradient per T time-steps is computed as the sum of gradients
  - each computed with respect to all parameters of the model
- Modeling a sequence entails using past data to compute current operations.
- This results in repeated multiplication of the same parameters.
- In any mathematical scenario, such repeated multiplication can result in:
  - values shrinking exponentially
    - the values become too small to give any significant slope for a direction
    - we cannot tell which direction the gradient should take next
  - values expanding exponentially
    - the values become too high
    - any direction taken may catapult the parameters to a far region, losing training around the previous region
- This provides a challenge for learning long term dependencies in a temporal sequence.

Solutions
---
- Gradient clipping may be used to alleviate exploding gradients.
  - This helps us avoid the consequences of cliff regions in the curve of the objective function.
  - One way is to clip the norm ||g|| of the gradient g:
    - avoids too much upward curvature

- Vanishing gradients remain a problem:
  - The value of the gradient of a long term interaction is much smaller than that of the gradient of a short term interaction.
  - It becomes difficult to learn long term interactions.
- The problem of vanishing gradients may be alleviated through upgrading the recurrent network model or through using a new model.

Upgrading the RNN
---
- introducing leaky units:
  - Leaky units are units with linear self connections:
    - they self-update using some weight w
  - If w is close to one, the units can sustain their values for a longer period of time.
- introducing skip connections:
  - Skip connections are connections between units 2 or more time-steps away.
  - The parameter values multiplied along these connections vanish more slowly than those multiplied along every connection in the sequence.
    - This preserves the value of the gradient for longer.
- removing connections
  - This entails removing length-1 connections and replacing them with longer connections.
  - This permits learning at multiple time-scales:
    - different frequencies for different groups of units
  - remove connections in layer t-1 and replace them with t-n connections where n > 1
- regularizing to encourage information flow
  - prevent the gradient from losing magnitude when it is back propagated

Remodeling the RNN
---
- Echo State Networks
  - learn only the output weights
  - map arbitrary length sequence to a fixed length vector
    - use linear predictor to learn the problem
  - function we want to optimize becomes convex
  - no need for iteration
- LSTM (Long Short Term Memory)
  - A recurrent network with cells instead of units.
  - A cell at time-step t hold some state s_t.
  - The state holds the memory at this time-step:
    - Only important memories must be kept.
    - Each cell is connected to gates that control what parameter values must be sustained:
      - input gate: what input features must be recorded
      - forget gate: what part of the state itself must be recorded
      - output gate: what output must be released
- GRU (Gated Recurrent Unit)
  - a single gating unit controls the forgetting factor and the decision to update the state unit
- Explicit Memory
  - memory networks
    - have a set of memory cells that store explicit memory
    - neural turing machine