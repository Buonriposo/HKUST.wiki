> ### Get online finance data
```
import pandas as pd
import pandas_datareader.data as web
df = web.DataReader('TSLA', 'yahoo', start = '2013-01-01', end = '2016-12-31')
```

> ### Plot long-term MA and short-term MA
```
import matplotlib.pyplot as plt
import numpy as np
tsla = df.close

short_MA = tsla.rolling(window = 20).mean() #20天的均值
long_MA = tsla.rolling(window = 100).mean() #100天的均值
indicator = np.where(short_MA > long_MA, 55, 5) #标记20-day MA超过100-day MA

plt.plot(tsla.index, tsla, label = 'TSLA', alpha = 0.3) #原股价
plt.plot(short_MA.index, short_MA, label = '20-day MA') #20-day MA
plt.plot(long_MA.index, long_MA, label = '100-day MA') #100-day MA
plt.plot(tsla.index, indicator, alpha = 0.3) #20-day MA超过100-day MA的标记线
plt.xlabel('Date')
plt.ylabel('price')
plt.legend(loc = best)
plt.show()
```
