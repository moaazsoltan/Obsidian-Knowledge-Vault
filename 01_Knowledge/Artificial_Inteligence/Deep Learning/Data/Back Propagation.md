---
aliases: dd408cff-2fd3-43ad-8667-1e552306e464
modified: 2026-02-04 17:00:35
---
# Why back propagate?
- Each node in a neural network contributes to the overall error in prediction (different contribution)
- A Node's contribution is driven by its wrights and bias
- Weight and biases need to be adjusted to lower the error contribution by each node.
- Different nodes weigh differently

# How Back Propagation Works
- Back propagation works in the reverse direction of forward propagation
- Start from output layer
- Compute delta value based on error value
- Apply felt value to adjust weight and biases in the layer
- Derive a new error value
- Back propagate the new error to the previous layers and repeat

![[01_Knowledge/Artificial_Inteligence/Deep Learning/Data/attachments/Pasted image 20250511160000.png]]
