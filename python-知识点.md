+ if i not in dict() 要比 if i in dict() 耗时。前者O（n）后者O（1）。
+ hash table 取value的操作：hash.get(key)
+ 二维数组预定义：
```python
    dp = [1] * n
```
+ 二维list数组扩大：
```python
   array = []
   array.append([])
   array[0].append(x)
```