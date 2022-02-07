> ### How does SVM work?

The main idea is to identify the optimal separating hyperplane which maximizes the margin of the training data.

> ### How to find the optimal hyperplane?

The optimal hyperplane should maximize the distance between the nearest points of each class.

> ### Advantages of SVM
* The very nature of convex optimization method ensures guaranteed optimality. The solustion is guaranteed to be a global minimum but not a local minimum
* SVM is suitable for both linearly and nonlinearly seperable data
* SVM works well on high dimensional data space
* SVM can work well on small training datasets as it doesn't rely on the entire data. The determination of hyperplane only depend on support vectors

> ### Disanvantages of SVM
* Not suitable for large datasets because the training time is high
* Hard to find a suitable kernel function to solve nonlinear problems
* Sensitive to missing data and less effective on noisy datasets that have overlapping classes