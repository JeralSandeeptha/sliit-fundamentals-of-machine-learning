# Imbalance Datasets

When we have multiclasses sometimes those classes datasets can be imbalance the data count

![Image](../../images/imb-01.png)

These types of data sets we can called as `Imbalance Dataset`

<br/>

## Examples

![Image](../../images/imb-02.png)

![Image](../../images/imb-03.png)

<br/>

## Why this cause to our modal

- If we train with data set if may lean into the class that has more data points

- For this type of models don't use accuracy score to evaluate the modal. Use other confusion matrix ways

<br/>

## Handle Imbalance Datasets

### Undersampling

Make lower the data count related to lowest data count class

![Image](../../images/imb-04.png)

### Oversampling

Make high the data count of lower dataset until it gets higher count class dataset

For this we are copy pasting the existing data points in lower data count class

![Image](../../images/imb-05.png)

### SMOTE

Like Oversampling but we are not going to copy paste data points. We are generate new data points

![Image](../../images/imb-06.png)
![Image](../../images/imb-07.png)
![Image](../../images/imb-08.png)
