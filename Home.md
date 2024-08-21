---
# KK专属代码块
---

```python
from mootdx.reader import Reader
# market 参数 std 为标准市场(就是股票), ext 为扩展市场(期货，黄金等)
# tdxdir 是通达信的数据目录, 根据自己的情况修改
reader = Reader.factory(market='std', tdxdir='C:/new_tdx')
# 读取日线数据
print(     reader.daily(symbol='873001')    )
exit()

# 先通达信库客户端，下载好了日线数据，然后使用这个库能直接读取day文件，，，超级无敌好用  
# 这个配置好了代码块，使用 mootdx，
# 还有超级多的功能，还能读取实时数据，有点厉害了
```



---


```python

cerebro.broker.set_coc(True) # 用途：适合在当前 bar 内（即在当前时间段的结束时）立即执行基于收盘价的订单的策略
如果不设置，那么就是以第二天的开盘价买入，


```


























































