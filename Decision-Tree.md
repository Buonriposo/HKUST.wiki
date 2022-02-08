> ### How to measure the quality of split?
Entropy measures the amount of uncertainty in dataset. 

Gain: (Impurity before split) - (Average Impurity after split)

When building decision trees, placing features with the highest information gain at the top of the tree will lead to highest quality decisons being made first.

> ### ID3 Algorithm
Core Idea: select the best feature that yields maximum information gain

Step:

1. Calculate the entropy of dataset
2. For every feature: calculate the entropy of all its possible values and calculate the information gain for the feature
3. Find the feature with the maximum information gain
4. Repeat step 2 and step 3

> ### C4.5 Algorithm
1. Use gain ratio to replace gain
2. Prune when buliding trees
3. Can process continuous data to discrete ones
3. Can deal with incomplete data

> ### Cart Algorithm
Core Idea: Use Gini index to replace entropy

> ### What if features are used up but there are still dirty sets?
Majority rule: The set will take the class with most values in this set

***

To avoid overfitting, we have two methods:
> ###  Early stopping(pre-pruning)
1. Control the maximum depth of tree to a certain level: when the maximum depth is achieved, we stop splitting.
2. Control the minimum number of a data in any leaf node: when the minimum leaf node size is achieved, we can decide not to split the decision nodes which contain too few data points.

> ### Pruning(post-pruning)
The key idea is: first grow a very large, complex tree and then prune it back to find an optimal subtree.

We find the optimal subtree by minimizing our cost function: minimize{ training classification error(T) + λL(T) }
* L(T) is the number of leaf nodes of the tree
* Smaller penalties tend to produce more complex models, which result in larger trees
* Larger penalties result in much smaller trees

For a given λ, we find the smallest pruned tree with the lowest prnalized error. Normally we can prune from bottom.

***

> ### Advantages
1. Easy to understand and easy to implement
2. No need to process data, like mean normalization, filling missing data
3. Not sensitive to missing values
4. Efficient. One trained tree can be used repeatedly

> ### Disadvantages
1. Easy to overfit( can be solved by pruning or random forest )
2. More features will result in more mistakes
3. Neglect the relationship among features
4. The choice of algorithms greatly affects the result. For example, ID3 will choose the feature with more values, while cart tends to choose the one with less values