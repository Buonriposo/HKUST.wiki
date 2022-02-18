> ### How does SVM work?
The main idea is to identify the optimal separating hyperplane which maximizes the margin of the training data.

> ### How to find the optimal hyperplane?
The optimal hyperplane should maximize the distance between the nearest points of each class.

> ### Advantages
* The very nature of convex optimization method ensures guaranteed optimality. The solustion is guaranteed to be a global minimum but not a local minimum
* SVM is suitable for both linearly and nonlinearly seperable data
* SVM works well on high dimensional data space
* SVM can work well on small training datasets as it doesn't rely on the entire data. The determination of hyperplane only depend on support vectors

> ### Disanvantages
* Not suitable for large datasets because the training time is high
* Hard to find a suitable kernel function to solve nonlinear problems
* Sensitive to missing data and less effective on noisy datasets that have overlapping classes

> ### Dual Problem
The optimal solution of the original problem p* is not less than the optimal solution of the dual problem d*. But if we want to solve the original problem through dual problem, we need p* = d*. That's what we call KKT condition.

**Week Duality: p\* >= d\***. It's always true, no matter whether the original problem is convex or not.

**Strong Dualiry: p\* = d\***. When original problem is convex, the strong duality holds, but the opposite may not be true. In fact, the sufficient and necessary condition of strong duality is KKT condition.

> ### Why do we use Lagrange Dual Algorithm in SVM?
1. It reduces the complexity of algorithm and gets problem easily solved.
2. When we deal with nonlinear classification problems, we need to increase the dimension. The sample dimension will be larger, so it's obvious that solving dual problem is a better way. 
3. Dual problem is a convex problem no matter what the original problem is. Then we can get global minimum easily.
4. Dual problem is a quadratic programming problem, we have many solvers in this field. 

***

> ### Kernel Function
Idea: When the sample can not be linearly classified in low dimension, we try to map them into higher dimension space.

φ: x —> φ(x) maps x into higher dimension space, then we have to compute the inner product (φ(xi), φ(xj)) in high dimension space. The calculation is very complex, so we want to find a function in original space, satisfying K(xi, xj) = (φ(xi), φ(xj)). It means that we don't need to calculate in high dimension space and then simplifies the calculation.  

> ### Gaussian Kernel
![](https://img-blog.csdnimg.cn/20181221225333518.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2E5NDA5MDI5NDA5MDI=,size_16,color_FFFFFF,t_70)
![](https://img-blog.csdnimg.cn/20181221225513965.png)

Then Gaussian Kernel can map 1-dimension space into infinite dimension space.