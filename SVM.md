> ### How does SVM work?

The main idea is to identify the optimal separating hyperplane which maximizes the margin of the training data.

> ### How to find the optimal hyperplane?

The optimal hyperplane should maximize the distance between the nearest points of each class.

> ### Dual Problem

The optimal solution of the original problem p* is not less than the optimal solution of the dual problem d*. But if we want to solve the original problem through dual problem, we need p* = d*. That's what we call KKT condition.

Week Duality: p* >= d*. It's always true, no matter whether the original problem is convex or not.

Strong Dualiry: p* = d*. When original problem is convex, the strong duality holds, but the opposite may not be true. In fact, the sufficient and necessary condition of strong duality is KKT condition.

> ### Why do we use Lagrange Dual Algorithm in SVM?

1. It reduces the complexity of algorithm and gets problem easily solved.
2. When we deal with nonlinear classification problems, we need to increase the dimension. The sample dimension will be larger, so it's obvious that solving dual problem is a better way. 
3. Dual problem is a convex problem no matter what the original problem is. Then we can get global minimum easily.
4. Dual problem is a quadratic programming problem, we have many solvers in this field. 

> ### Advantages
* The very nature of convex optimization method ensures guaranteed optimality. The solustion is guaranteed to be a global minimum but not a local minimum
* SVM is suitable for both linearly and nonlinearly seperable data
* SVM works well on high dimensional data space
* SVM can work well on small training datasets as it doesn't rely on the entire data. The determination of hyperplane only depend on support vectors

> ### Disanvantages
* Not suitable for large datasets because the training time is high
* Hard to find a suitable kernel function to solve nonlinear problems
* Sensitive to missing data and less effective on noisy datasets that have overlapping classes