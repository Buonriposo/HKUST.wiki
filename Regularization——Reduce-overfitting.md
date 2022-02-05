### L2 Regularization
> 1. Regularized cost function = J(B) + 1/2C * sum(βi^2)
> 2. Regularized cost function = C * J(B) + 1/2 * sum(βi^2)

* The higher the C is, the less the model is regularized
* C = 1 is the default value in Python

### L1 regularization
> Regularized cost function = C * J(B) + 1/2 * sum(abs(βi))
* LASSO is a well-known regularized model in ML with a l1 penalty function
* LASSO can eliminate the parameters of the least important features by setting them to zero

