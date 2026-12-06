# Feature Scaling

![Image](../../images/fscaling-01.png)

- **Feature Scaling** is a data preprocessing technique that adjusts numerical features onto a similar scale so no single feature dominates a machine learning model.
- It is also commonly called **data normalization** or **feature normalization**.
- We can only do feature scaling for numerical values

<br/>

## Why It Matters

- **Prevents scale dominance**:
A feature like salary (in tens of thousands) can outweigh age (in tens) during distance or weight calculations.
- **Speeds up training**:
Balanced scales help gradient descent and neural networks converge faster and more stably.
- **Improves distance and margin models**:
Algorithms like K-Nearest Neighbors (KNN), K-Means, Support Vector Machines (SVM), and Principal Component Analysis (PCA) rely on distances, variances, or margins that break when scales differ widely.
- **Not always needed**:
Tree-based models (like decision trees and random forests) split on thresholds one feature at a time, so scaling rarely changes their results.

<br/>

## Scaling Types

- Normalization
- Standadization

### Normalization

![Image](../../images/normalization-01.png)

### Standadization

![Image](../../images/standadization-01.png)

<br/>

## Example

![Image](../../images/fscaling-02.png)
