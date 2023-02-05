| Underfit | Overfit | 
| --- | --- |
| Predictions skips lot of training targets | Prediction catches almost all of training targets |
| High Bias | High Variance | 


## Options to address Overfitting
1. Collect more data, this will help to generalize
2. Use fewer features with intuition of what are good features
3. Regularization - Reduce size of selective parameters to reduce the effect of some of the features instead of choice 2 that suggests completely removing the features

## Regularization
- The general philosophy about regularization is to reduce the impact of all the parameters enough to smoothen out overfitting
- This can be achieved by adding additional value to cost function, that is just about enough to smoothen the overfitting
- Preferred option to address overfitting
- reduce the value of some parameters (w[j]) to reduce the effect of some of the features
- Usual practice is to not reduce value of b 


## Cost Function with Regularization - Linear Regression / Logistic Regression

<img width="979" alt="Screen Shot 2023-01-22 at 1 59 05 PM" src="https://user-images.githubusercontent.com/30515738/213934559-53134759-2157-4367-a9dd-cd9c723fb013.png">



- The cost function is same as above with the only difference is that the function f is a sigmoid function in Logistic Regression


## Gradient Descent with Regularization - Linear Regression / Logistic Regression
- Repeat until converge
<img width="871" alt="Screen Shot 2023-01-22 at 7 46 36 PM" src="https://user-images.githubusercontent.com/30515738/213949640-6ce7490f-7762-4aed-8ccc-99e11ae9ef51.png">


### Partial derivatives required for Gradient Descent
- Gradient calculation (partial derivatives) are almost identical between Linear and Logistic regression with only difference is how function `f(x)` is calculated
<img width="446" alt="Screen Shot 2023-01-22 at 7 47 52 PM" src="https://user-images.githubusercontent.com/30515738/213949691-b1025a4d-3d0a-48ab-98f4-3a6f4f019aa5.png">


## Regularization in Neural Network

<img width="647" alt="Screen Shot 2023-02-05 at 4 20 19 PM" src="https://user-images.githubusercontent.com/30515738/216847144-586bdfe7-eb66-488f-9273-fb36e5dc21e1.png">

Regularized Model:
`L1 = Dense(units=20, activation='relu', kernel_regularizer=L2(0.01))`




