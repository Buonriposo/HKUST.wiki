> ### Rough Step
1. Choose a suitable k
2. Choose k samples as clustering centers
3. For every sample, calculate the distance from all centers and assign it to the class with the smallest distance
4. For every class, recalculate the new clustering center
5. Repeat step 3 and 4 until convergence or every change is adequately small

> ### elbow method to choose k
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
from sklearn import datasets

iris = datasets.load_iris()
df = pd.DataFrame(iris['data'])
SSE = []
for k in range(1,10):
    estimator = KMeans(n_clusters = k)
    estimator.fit(df)
    SSE.append(estimator.inertia_)

plt.figure(figsize = (16,9))
plt.plot(range(1,10), SSE, 'bx-')
plt.xlabel('k')
plt.ylabel('SSE')
plt.title('elbow method')
```

> ### Advantages
1. The convergence speed is fast
2. The only parameter is k
3. The clustering result is great

> ### Disanvantages
1. Hard to choose k
2. Sensitve to the choice of initial clustering centers
3. Sensitive to outliers
4. Not appropriate for nonconvex datasets and datasets with extremely different class sizes

***

> ### K-Means++
1. Randomly choose a sample as clustering center
2. For every sample, calculate the distance from the nearest clustering center among all selected centers: D(x)
3. Choose a new sample as new clustering center, the rule is: the larger D(x), the higher probability
4. Repeac step 2 and 3 until k centers are selected
5. Use the k centers as initial clustering centers to implement k-Means algorithm

> ### elken K-Means
Core idea: Use the triangle rule to reduce calculation

If we know the distance between two centers D(j1,j2) and the distance between Xi and j1 D(Xi,j1), we can calculate if 2D(Xi,j1) <= D(j1,j2). If so, we can get D(Xi,j1) < D(Xi,j2), then we don't need to calculte D(Xi,j2).

> ### Mini-Batch K-Means
Core idea: Use a part of dataset to implement K-Means clustering.

We choose a suitable batch size and only use data with batch size to implement clustering. To enhance accuracy, we repeat this process for a couple of times and choose the best clusters. 

