---
aliases: 6d8d7454-b3f5-4f9b-a241-b0a9ee7dad79
modified: 2026-02-09 20:57:32
---
- One output layer, produces desired Y
- Has its own weights and biases
- its Activation function differs from the hidden layer
	- Softmax activation used for classification  problems
	- May need post processing to convert to business values
- Output layer size depends on the problem
	- 1 for binary classification
	- n for n-class classification
	- 1 for regression problems
	- Vary based on other problem domains
	
	