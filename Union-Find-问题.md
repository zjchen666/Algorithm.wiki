## Union Find ##
### 模版 ###
   + 使用 count 计算总的联通分量。
   + 二维矩阵 id数组 的长度为 M*N
```python
    def find(self, p, id):
        while p != id[p]:
            p = id[p]
        return p #return 很重要

    def compressFind(self, p, id):
        #find root
        q = p
        while q != id[q]:
            q = id[q]
        root = q

        #compress path
        while p != id[p]:
            p = id[p]
            id[p] = root
        return p

    def union(self, p, q, id, result):
        pRoot = self.find(p, id)
        qRoot = self.find(q, id)
        
        if pRoot == qRoot:
            # return or output results
            return 
        else:
            id[pRoot] = qRoot
        count -= 1 #求联通分量数目
```