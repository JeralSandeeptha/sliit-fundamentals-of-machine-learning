# Cluster Validation | Silhouette Score

In Unsupervised Learning we haven't labled data to compare and can't draw confusion matrix. In that case, we cant use those matrix evaluation methods to validate clusters. Thats why we need cluster validations

<br/>

## Cohesion

It's better to close data points. When `intra cluster distance` is low it means good

![Image](../../images/cv-01.png)

![Image](../../images/cv-03.png)

<br/>

## Seperation

It's better to have long distance clusters. When `inter cluster distance` is high it means good

![Image](../../images/cv-02.png)

![Image](../../images/cv-04.png)

<br/>

## Silhouette Score

`Silhouette Score` sit between +1 and -1. If the score is more into +1 it's good

![Image](../../images/cv-05.png)

![Image](../../images/cv-06.png)

<br/>

## Example

![Image](../../images/cv-07.png)
