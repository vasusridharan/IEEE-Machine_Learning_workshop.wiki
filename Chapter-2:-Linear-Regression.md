## Linear Regression
**_Linear Regression_** is a machine learning algorithm based on [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning#:~:text=Supervised%20learning%20is%20the%20machine,a%20set%20of%20training%20examples.), a technique used to analyze a linear relationship between input variables and a single output variable. A linear relationship means that the data points tend to follow a straight line. Simple linear regression involves only a single input variable. **Figure 1** shows a data set with a linear relationship.
 
![2](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/2.png)

**Fig 1**. A sample data set with a linear relationship.

Linear Regression performs a **regression task**. Regression models a target prediction value based on independent variables. It is mostly used for finding out the relationship between variables and forecasting. Different regression models differ based on – the kind of relationship between dependent and independent variables, they are considering and the number of independent variables being used.
This tutorial is going to demonstrate how to use the various Python libraries to implement linear regression on a given dataset. We will demonstrate a binary linear model as this will be easier to visualize.

Our goal is to find the line that best models the path of the data points called a line of best fit. The equation below, is an example of a linear equation.

![4](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/4.png)

where,

x: input training data (univariate – one input variable(parameter))

y: labels to data (supervised learning)

When training the model – it fits the best line to predict the value of y for a given value of x. The model gets the best regression fit line by finding the best ao and a1 values.

a0: intercept

a1: coefficient of x

_Fig. 2_ shows the data set we use in _Fig. 1 _with a line of best fit through it.

![3](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/3.png)

**Fig. 2** The data set from Fig. 1 with a line of best fit

## Use Cases
Linear regression is a good choice when there is a linear relationship between your independent and dependent variables and you are trying to predict continuous values _Fig.1_. It is not a good choice when the relationship between independent and dependent variables is more complicated or when outputs are discrete values. For example, Figure 3 shows a data set that does not have a linear relationship so linear regression would not be a good choice.

![12](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/12.png)

**Fig.3**. A sample data set without a linear relationship

We can still apply transformations to data so that it appears to be linear which is out of the scope of the tutorial. For example, you could apply a logarithm to exponential data to flatten it out. Then you can use linear regression on the transformed data. One method of transforming data in sklearn is explained in this [link](https://scikit-learn.org/stable/modules/generated/sklearn.compose.TransformedTargetRegressor.html).

## Mathematical Explanation
Suppose we are given a dataset

![5](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/5.jpg)

Given is a Work vs Experience dataset of a company and the task is to predict the salary of a employee based on his / her work experience.

Iteration 1 : In the start, a0 and a1 values are randomly choosen. Let us suppose, a0 = 0 and a1 = 0.

1. Predicted values after iteration 1 with Linear regression hypothesis.

![6](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/6.jpg)

2. Error Function

![11](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/11.jpg)

![7](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/7.jpg)

3.Updating a0 and a1 values using error deviation

![8](https://github.com/vasusridharan/IEEE-Machine_Learning_workshop/blob/master/Tutorial2/8.jpg)

Iteration 2 : Now, similar to iteration no. 1 performed above we will again calculate error and update aj values using error function.
We will keep on iterating until error function doesn’t reduce further. At that point, model achieves best a values. Using these a values in the model hypothesis will give the best prediction results.
