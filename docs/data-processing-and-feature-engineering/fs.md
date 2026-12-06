# Feature Selection

- **Feature selection** in machine learning is the process of choosing a subset of the most relevant input variables (features) from a dataset to train a model while discarding irrelevant, noisy, or redundant ones

- feature selection keeps the original features unchanged, preserving their direct meaning

<br/>

If we have small data count when the features count gets higher modal performance is also get low
![Image](../../images/fs-01.png)

<br/>

![Image](../../images/fs-02.png)

## Variance

Variance measures how much a model's predictions change when trained on different subsets of training data

Remove low variance features

![Image](../../images/fs-03.png)
![Image](../../images/fs-04.png)

So in here we remove `Physics Feature` since it has low vairance value

<br/>

## Correlation

![Image](../../images/fs-05.png)

This has strong relashionship between features
![Image](../../images/fs-06.png)

This has week relashionships between features
![Image](../../images/fs-07.png)
![Image](../../images/fs-08.png)

So if we have string correlations we removed those features because those are strong relashionships between both of them. It was redundant that's why we are removing
