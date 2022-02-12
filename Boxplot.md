> Boxplot is commonly used to detect outliers.

Method 1: use **plot.box** object of dataframe
```python
import pandas as pd
df = pd.read_csv('data.csv')
df.plot.box()
plt.show()
```

Method 2: use **boxplot** object of dataframe
```python
import pandas as pd
df = pd.read_csv('data.csv')
df.boxplot(column = 'data', by = 'time') #关键字column选择要作图的数据，by选择横坐标
plt.show()
```

