> ### Main idea
To predict a new value x, we use the class that has most values in x's k nearest values

> ### Distance
The most common method is Euclidean Distance.

> ### Choice of k
Increase k from 1 and compare 'accuracy_score' or variance to choose the best k

> ### Feature
* No need to make assumptions about data and model (The opposite example is: we need to assume the model is a straight line)
* Don't need too many trainings

> ### Advantages
* The theory is simple so that it's easy to implement
* It takes short time to train
* Not sensitive to outliers

> ### Disadvantages
* The prediction result may be bad if the sizes of each class are different
* Need to compute distances among all data in every classification
* Hard to find an appropriate k