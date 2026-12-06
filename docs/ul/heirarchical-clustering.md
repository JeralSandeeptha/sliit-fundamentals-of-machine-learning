# Heirarchical Clustering

`Hierarchical Clustering is an unsupervised machine learning technique that groups data points into a nested tree of clusters based on similarity

- Don't use a `K Value`

- It creates a visual hierarchy called a `dendrogram` that maps out how data points merge or split at various levels of similarity

<br/>

## Types

![Image](../../images/hc-01.png)

<br/>

## How It Works

1.At the first algo considered all the data points as seperate clusters.
![Image](../../images/hc-02.png)

Their center also has it's own area

![Image](../../images/hc-03.png)

<br />

2.Measure the distance between data points and select most closest clusters and combine them. After that it update the dendrogram

![Image](../../images/hc-04.png)

<br/>

3.Repeat the process (check clusters distance --> combine closest clusters)

![Image](../../images/hc-05.png)
![Image](../../images/hc-06.png)

This process will continue until all data points becomes into a single cluster

![Image](../../images/hc-07.png)

<br/>

![Image](../../images/hc-08.png)
