---
aliases: 4239139d-244e-43e7-95e1-2ed61af6b6bb
modified: 2026-02-09 20:57:45
---
 Example: 5-Fold Cross-Validation: iterated train-test splitting
   -> For each fold:
      -> Train your model on pair (X_train, y_train)
      -> Evaluate/test your odel on "X_test" to get "y_test_pred"
      -> Compare "y_test" and "y_test_pred" to find some scores ("accuracy", "recall", "precision", "F1-score") --> Confusion
      -> Accuracy:  (TP+TN)/(TP+TN+FP+FN)
      -> Recall (sensitivity) (measure performance over the actual positive cases):    (TP)/(TP+FN)
      -> Precision (measure performance over your alarm cases): TP/(TP+FP)
      -> F1-Score (special avg. of Recall and Precision): (2*Recall*Precision)/(Recall+Precision)
      -> F1-Score: handles class imbalance problem