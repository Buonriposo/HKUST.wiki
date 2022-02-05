## Formula
> ### β = (XTX)-1 * XTy

## Comparison of gradient descent and normal equation
> ### Gradient Descent
* Need to choose α
* Need many iterations
* o(kn^2)
* Works well when n is large

> ### Normal Equation
* No need to choose α
* No need to iterate
* o(n^3) and need (XTX)-1
* Slow if n is very large

### If XTX is noninvertible, the reasons may be:
1. Redundant features (Linearly dependent)
2. Too many features