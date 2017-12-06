## Union Find ##
### 模版 ###
```python
    def find(self, p, id):
        while p != id[p]:
            p = id[p]
        return p

    def union(self, p, q, id, result):
        pRoot = self.find(p, id)
        qRoot = self.find(q, id)
        
        if pRoot == qRoot:
            # return or output results
            return 
        else:
            id[pRoot] = qRoot
```