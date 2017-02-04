- Recurrent neural networks are used for processing temporal sequences
  - Process a sequence of values x_1 … x_t
  - Process sequences of variable length
  - Use the same parameters at each time-step
  - Share parameters across different parts of the model: sharing the same weight matrices across several time-steps
  - Parameters could be:
    - Weight matrix U connecting input x_t to hidden layer h_t
    - Weight matrix W connecting hidden layer h_t-1 to hidden layer h_t
    - Weight matrix W connecting output layer o_t-1 to hidden layer h_t
    - Weight matrix V connecting hidden layer h_t to output layer o_t


- Any function involving recurrence can be represented as a recurrent neural network


- Recurrent neural networks are used in language modeling to predict the next word in a sequence of words


- Sequential feedforward propagation and sequential back propagation are very expensive tasks
  - Operation complexity is O(T) where T is the number of time-steps
  - Memory complexity is O(T) where T is the number of time-steps
- One way to parallelize computation is to use teacher forcing
  - The recurrent neural network architecture would constitute two parameters:
    - Weight matrix U representing the connections between input layer x_t and hidden layer h_t
    - Weight matrix W representing the connections between target value y_t-1 and hidden layer h_t
  - This way, the training computations at every time-step can be done in parallel, only requiring the input at that time-step and the target value at that time-step
  - This presents one challenge: the output/target values need to be representative of the entire state of our system at a specific time-step, since only in this way would the hidden layer of the following time-step receive significant information about past time-steps in the sequence
