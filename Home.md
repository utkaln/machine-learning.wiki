Welcome to the machine-learning wiki!

### Shortcut to Advanced Topics
- Linear Regression [Basics](Linear-Regression-Basics)
- Linear Regression [[Feature-Scaling]]
- Logistic Regression (Classification) [Basics](Logistic-Regression-Basics)
- [[Concepts-of-Fitness-and-Regularization]]
- [[Neural-Network-Basics]]
- Basics of [[Matrix-Multiplication]]


## Basics of Training Data for Prediction
- Contrast between Logistic Regression (Using Numpy) vs. Neural Network (using Tensorflow)

| Step | Logistic Regression | Neural Network | 
| --- | --- | --- |
| 1. Define Model | `z = np.dot(w,x) + b` `f_x = 1/ (1+ np.exp(-z)` | `model = Sequential( [ Dense() Dense() Dense() ... ] )` | 
| 2. Compute Loss and Cost (avg. Loss) | `loss = -y * np.log(f_x) - (1-y) * np.log(1 - f_x)` | `model.compile(loss = BinaryCrossentropy())` | 
| 3. Minimize Loss (Gradient Descent) | `w = w - alpha * dj_dw` `b = b - alpha * dj_db` | `model.fit(X,y, epochs=100)` |
 
