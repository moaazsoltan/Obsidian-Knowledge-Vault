---
aliases: caa2307d-8281-40c7-aac8-bf2fd79306ed
modified: 2026-02-04 17:00:35
---
> Help control the number of passes in a Neural network during the learning process

# Batch
- A set of training samples set through ANN in a single pass
- The training data can be divided into one or more batches
- Training data is sent to the ANN one batch a times and does froward propagation
- Cost estimated and parameters updates one batch at a time
- When the next batch come sit it'll have a new set of weights and biases to work wtih
# Twp Types of [[01_Knowledge/Artificial_Inteligence/Deep Learning/Data/Gradient Descent]]
- Batch gradient descent: batch size = training set size
- Min-batch gradient descent: batch size < training set size
- Typical batches sizes are generally saved on $2^x$ sizes such as 32, 64, 128 and so on

# Epoch
- The number of times the entire training set is sent through an ANN is called EPOCH
- An Epoch has one or more batches
- The training process completes when all epochs is complete
- When all Epochs are completed then training is completed
- Higher Epoch sizes may lead to better accuracy

# Epoch and Batch Example
- Training set size = 1000, batch size = 128, epoch = 50
- Batches per epoch = ceil(100/128) = 8
- Total iterations (passes) through ANN = $8 * 5= 400$
	- This means the weights and biases are updated 400 times
- Batch sizes and epoch are hyperparameters that can be tuned to improve model accuracy

