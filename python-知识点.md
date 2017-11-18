+ if i not in dict() 要比 if i in dict() 耗时。前者O（n）后者O（1）。
   用 if None == dict.get() 最快
+ hash table 取value的操作：hash.get(key)
+ 二维数组预定义：
```python
matrix = [[0 for i in range(3)] for i in range(3)]
```
以下是错误的
```python
>>> a = [[1]] * 5
>>> a
[[1], [1], [1], [1], [1]]
>>> a = [1] * 5
>>> a
[1, 1, 1, 1, 1]
```
+ 二维list数组扩大：
```python
   array = []
   array.append([])
   array[0].append(x)
```
+ 所有括号外的运算符都要空格
```python
   list[i] % list[j]
```