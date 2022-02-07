> ### Base idea
Bayes' theorem: P(A|B) = P(B|A) * P(A) / P(B)

> ### Main Goal
For every class, we have P(Y = Yk | X = Xtest). For the class k that satisfies k = argmax P(Y = Yk | X = Xtest), we predict the test data belong to this class.

> ### Why do we need the independence among different features?
If we assume the features are independent on condition, then we can find needed features in respective space and don't need to search them in whole space. Besides, the needed features are sparse in whole space, so it's easy to get a zero.

> ### Laplace Smoothing
In case that some probability may be zero, we can use the method of Laplace smoothing. By applying this method, we have:

P(xi | y = H) = (nxi + α) / (ny=H + Ni * α)

Here, Ni is the number of all possible values of ith class. 0 < α < 1

> ### Advantages
* The classification is efficiency and the training speed is fast
* Can train on new added data in real time

> ### Disadvantages
* If assumption of independence fails, the classification result may be bad
* Need to know prior probability, which is sometimes based on the assumption of distributions. Bad assumption can lead to bad result
