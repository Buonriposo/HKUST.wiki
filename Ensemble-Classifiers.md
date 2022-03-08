> ### Ensemble
Ensemble: many weak classifiers --> strong classifier

Note that finding many weak classifiers can be a lot easier than directly finding a single strong classifier.

Many weak classifiers are required, so we need many different sets of data to learn. One practical problem is: hard to get more data.

Therefore, reweighting data can be used to self-generate many 'new' data to learn ( Boosting )

> ### Bagging
Bagging comes from bootstrapping and aggregation. It creates a set of weak classifiers from randomly selected subset of training data with replacement ( bootstrapping method ) and then aggregates the votes ( majority voting ) from different weak classifiers to decide the final class of the test object.

The procedure of bootstrapping:
1. Given the sample data { X1, X2,...,Xn} , we randomly draw a sample of size n with replacement
2. Estimate the statistic θ using the data drawn in step 1
3. Repeat the procedure for sufficiently B times, we get B estimates of θ

> ### Random Forest
Except for bagging, random forest creates a set of decision trees from randomly selected data ( Bootstrapping method ) and randomly taken a subset of k features at each split——this works to avoid using similar trees. Then it aggregates the votes from different decision trees to decide the final class of the test object.

> ### AdaBoost
This is done by:
1. Build a model from the training data
2. Sequentially create a next model that attempts to correct the errors from the previous model.

Models are then aggregated until the training set is predicted perfectly or a target number of models is created.

Reweighting: more weights to misclassified data, less weights to correctly classified data

> ### Comparison between Random Forest and AdaBoost
Random Forest
1. The training data are drawn randomly with replacement
2. All classifiers have the same weight
3. Classifiers can run together

AdaBoost
1. The training data are based on previous result 
2. The classifiers with less classification error have higher weights
3. Classifiers can only run in order

***


> ### Gradient Boosting Decision Tree ( GBDT )
Comparison with AdaBoost:
* AdaBoost identifies the high weights attached to each of the misclassified training data. It can be formulated as a gradient descent procedure with an exponential loss function.
* Gradient Boosting identifies the gradients of loss function. In terms of loss functions, Gradient Boosting generalizes AdaBoost in order to handle a variety of loss function on the skill of gradient descent.

> ### Comparison between XGBoost and BGDT
1. XGboost takes 2-order Talor Expansion in loss function, which can accelarate the convence of model. 
2. In the training process, XGBoost will automatically learn a default classification direction for missing data.
3. Add a decay factor, or called learning rate, which can reduce the impact of the added tree on the original model and make the number of trees more.
4. Add a regular term to the original GBDT model, and place a constraint on the weight of the leaf nodes of the tree.

> ### Voting classifier
Except the ensemble methods like bagging and boosting that we combine many weaker classifiers in the same type, we can also aggregate many different uncorrelated classifiers to generate a more robust ensemble classifier.

A simple way to do that is to combine the predictions of each classifier and then predict the class:
1. Most classifiers agree
2. Based on the average predictive probability
3. Based on weighted average predictive probability

The mojority-vote classifier is called a hard-voting classifier, while others are called soft-voting classifiers.