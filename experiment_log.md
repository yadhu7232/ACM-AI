# Experiment Log

Experiment 1
------------
Baseline Logistic Regression

Accuracy : 0.9134
Recall : 0.2590

Observation:
Model predicts majority class well but misses many positive samples.

------------------------------------------------------------

Experiment 2
------------
Added class_weight="balanced"

Accuracy : 0.7834
Recall : 0.7754

Observation:
Recall increased significantly by assigning higher importance to the minority class.

------------------------------------------------------------

Experiment 3
------------
GridSearchCV

Best Parameters

C = 0.01
solver = liblinear

Recall = 0.7764

Observation:
Hyperparameter tuning produced a slight improvement.

------------------------------------------------------------

Experiment 4
------------
Feature Engineering

Added

• feature_sum
• feature_mean
• feature_std
• feature_max
• feature_min

Accuracy : 0.7912
Recall : 0.7813

Observation:
Statistical features slightly improved recall while maintaining reasonable performance.