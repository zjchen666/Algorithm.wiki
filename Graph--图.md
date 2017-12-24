## 主要算法 ##
   + DFS, BFS, Union Find 
   + 遍历图 （BFS/DFS）
   + 寻找最短路径。(BFS)
   + 判断是否联通。 (union find)
   + 找寻所有联通分量。(union find)
   + 检测环 (DFS)
   + 双色问题

### DFS search 模版 ###
```python
   def graph_search(self, node):
       marked = set()
       dfs(node, marked)

   def dfs(self, node, marked):
       marked.add(root)
       for w in node.neighbors:
           if w not in marked:
               dfs(w, marked)
```
# 无向图 #
 place holder

# 有向图 #
## 判断 Has Circle ##
  + marked判断 不要漏掉。
  + on_stack判断， 是w而不是v。
  + 输入是边的话如何创建图，数据结构：list + set。

## topological sort ##
  + BFS. 从indegree 为0的vertex开始。
  + DFS 逆后序输出结果即可。

```python
class Solution(object):
    def canFinish(self, numCourses, prerequisites):
        """
        :type numCourses: int
        :type prerequisites: List[List[int]]
        :rtype: bool
        """
        on_stack = [False for i in range(numCourses)]
        marked = [False for i in range(numCourses)]
        graph = [set() for i in range(numCourses)]
        self.has_circle = False
        for v, w in prerequisites:
            graph[v].add(w)    
        
        for v in range(numCourses):
            if not marked[v]:
                self.dfs(v, graph, on_stack, marked)
        return not self.has_circle
    
    def dfs(self, v, graph, on_stack, marked):        
        if self.has_circle == True:
            return
        
        marked[v] = True
        on_stack[v] = True
        for w in graph[v]:
            if marked[w] != True:
                self.dfs(w, graph, on_stack, marked)
            elif on_stack[w] == True:
                self.has_circle = True
        on_stack[v] = False
```