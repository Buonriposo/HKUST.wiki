> ### GD Algorithm
``` 
repeat until convergence{
θj := θj - α * (dJ(θ)/dθj)
}
```

> ### SGD
1. Randomly shuffle dataset
2. Algorithm
```
repeat until convergence
{
  for i = 1,...,n
    {
      θj := θj - α(θ0 + θ1xi1 - yi) * xij
    }
}
```

> ### Batch Gradient Descent
* Use all dataset at every step
* Slow and very costly for large dataset

> ### Stochastic Gradient Descent
* Base on a single training sample
* The resulting path towards the global minimum is not 'direct' as in Batch GD, but may go 'zig-zag' path

> ### Mini-Batch Gradient Descent
* Combine BGD and SGD, use 1<k<n training samples

> ### Learning Rate
* If J(B) ever increases with iterations, we need to decrease α. For sufficiently small α, J(B) should decrease on every iteration. 
* If α is too small, gradient descent can be slow to converge.
* If α is too large, gradient descent can overshoot.
* Gradient Descent can converge to a local minimum, even with α fixed, since dJ(B)/dB will become smaller as it approaches a local minimum.

