## Softmax

* * * `softmax` is a popular algorithm when the classification can have more than 2 values. 
* * * The fundamentals of  softmax lies in the probability calculation of the possible values

```py
z_j = W[j] * X + b[j]
a_j = np.exp(z_j) / ((np.exp(z_1) + (np.exp(z_2) + ... + (np.exp(z_n) +)

```
* * * Loss calculation:
```py
loss = 
-log a1 if y = 1
-log a2 if y = 2 
...
```