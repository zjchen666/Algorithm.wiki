1.if i not in dict() 要比 if i in dict() 耗时。前者O（n）后者O（1）。
2.hash table 取value的操作：hash.get(key)