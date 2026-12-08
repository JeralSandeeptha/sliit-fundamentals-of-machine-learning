# K-Means Clustering

`K-means clustering` is an unsupervised machine learning algorithm that partitions a set of unlabeled data points into a predefined number (k) of distinct, non-overlapping groups (clusters)

<br/>

1. `Specify k`: Choose the number of clusters you want to create.

![Image](../../images/kmc-01.png)

<br/>

2. Select random data point according to `K value`.

![Image](../../images/kmc-02.png)

<br/>

3. Calculate the distance to other data points and select the closest data points to eachone.

![Image](../../images/kmc-03.png)

<br/>

4. Create the clusters and specify the centers of those clusters.

![Image](../../images/kmc-04.png)

<br/>

5. Now select the data points and lookw which cluster is the nearest.

![Image](../../images/kmc-05.png)

<br/>

6. Then again choose the current cluster center

![Image](../../images/kmc-06.png)

<br/>

7. `Repeat the process`: Alternate the assignment and update steps until the centroids no longer move significantly or a maximum number of iterations is reached (convergence).

![Image](../../images/kmc-07.png)

<br/>

## Select K Value

Can use distance methods to get the correct `K Values`

![Image](../../images/kmc-08.png)

We need to get the number that starts to see the huge change (Which mean seperate clusters)

![Image](../../images/kmc-08.png)

<br/>

## Example

[View Example](../../python/k-means/K-Means%20Implementation.ipynb)
