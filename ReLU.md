The ReLU (Rectified Linear Unit) is a popular activation function.

`f(x) = max(0, x)`  

where x is the input value. The ReLU function returns the input value if it is greater than or equal to zero, and 0 if it is less than zero.
Here's an example to illustrate how the ReLU function works:
Suppose the input to a ReLU neuron is x = -3. The output of the neuron would be: `f(-3) = max(0, -3) = 0`  
Suppose the input to the same neuron is x = 5. The output of the neuron would be: `f(5) = max(0, 5) = 5`  

The ReLU function is useful because it introduces non-linearity into the neural network, allowing it to learn complex and non-linear patterns in the data. It is also computationally efficient, which makes it well-suited for large-scale deep learning applications.

In summary, the ReLU function can be expressed using the following formula:
`f(x) = max(0, x)`  

where x is the input value. If x is greater than or equal to 0, the output is x. If x is less than 0, the output is 0.