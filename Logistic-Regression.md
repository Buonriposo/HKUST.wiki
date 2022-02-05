> ### Do we need data normalization in logistic regression?
No, the standard logistic regression model is for a binary-choice classification, which is based on probability.

> ### Why do we need activation function? How?
We need to map the original data to [0, 1]. We can categorize data into several groups and plot mean output value of each group. According to the plot, we can find an appropriate function, like sigmoid function.


***



In logistic regression model, the least-squared approach can not be used since its non-convex cost function is hard to optimize. So we use the method of maximum likelihood estimation. The whole process is:
1. Determine log-likelihood function l(B)
2. The cost function is the negative of the log-likelihood function: J(B) = -l(B)
3. Use Gradient Descent Algorithm to optimize J(B)