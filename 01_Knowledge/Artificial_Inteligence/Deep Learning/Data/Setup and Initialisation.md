---
aliases: ee322daf-084f-412e-8d33-211f865c8bbc
modified: 2026-02-09 20:57:48
---
# Initial Processing
## Splitting Input
- Training Set: Used to fit the parameters
- Validation Set: Used for model selection/Tuning
- Test set: Used to measure the final model performance
- Usual split training:  validation : test 80:10:10
# Model Architecture and Hyperparameters
### **Select Values for the mode** 
- Layers and node sin the layer, activation functions
- Hyper parameters
### Selection Criteria
- Initial selection based on intuition/reference
- Adjustment based on results
# Weight Initialisation
- All weights and bias parameters need to be initialised to some value before we start training
- Zero Initialisation: Initialise all values to zero; **Not Recommended**
- Random initialisation: initialise to random values from a standard normal distribution (mean=0, SD=1)