# Methods

## Feature Importance

_`class class FeatureBridge.feature_importance_score(*)`_

Parameters:
None

Attributes:
None

Output Example:
```
Feature: crim (0), Score: 0.39030
Feature: zn (1), Score: 0.52751
Feature: indus (2), Score: 0.22896
Feature: chas (3), Score: 0.18584
Feature: nox (4), Score: 9.85505
Feature: rm (5), Score: 23.94361
Feature: age (6), Score: 0.04747
Feature: dis (7), Score: 5.59984
Feature: rad (8), Score: 2.92259
Feature: tax (9), Score: 5.03544
Feature: ptratio (10), Score: 17.58346
Feature: b (11), Score: 3.32124
Feature: lstat (12), Score: 6.63980
```

The above example shows the feature's importance **not in** percentage but by absolute value.
Feature rm (5) is providing an absolute value of 23.62 to the prediction y
