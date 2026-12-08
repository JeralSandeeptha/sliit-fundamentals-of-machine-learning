# Principle Component Analysis | PCA

`Principal Component Analysis (PCA)` is an unsupervised machine learning and statistics technique used for dimensionality reduction

## How It Works

**1.Calculate the Covariance Matrix**

![Image](../../images/pca-01.png)

<br/>

**2.Calculate Eigen Vectors**

A --> Covariance Matrix
Lamda --> Eigen Values
I --> Identity Matrix (diagonal values = 1 and others = 0 values)

![Image](../../images/pca-02.png)

<br/>

Find the big number eigen values count similar to wanted feature count (In here, only one. So big value is `9.383`)

![Image](../../images/pca-03.png)

<br/>

**3.Find Normalized Eigen Vector**

![Image](../../images/pca-04.png)

<br/>

**4.Derive New Dataset**

Based on the lambda values need to calculate feature values

![Image](../../images/pca-05.png)
