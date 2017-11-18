```python
void dfs()//参数用来表示状态
{
    if(到达终点状态)
    {
        ...//根据题意来添加, 略如，输出结果
        return;
    }
    if(越界或者是不符合法状态)
    {
        return;
    }

    for(扩展方式)
    {
        if(扩展方式所达到状态合法)
        {
            ....//根据题意来添加
            标记；
            if (符合条件) //剪枝
                dfs（）；
            还原标记； 
        }
    }
}
```
## DFS Graph 搜素 ##
   + 遍历图 （BFS）
   + 寻找路径。(BFS)
   + 判断是否联通。 (union find)
   + 找寻所有联通分量。(union find)
   + 检测环
   + 双色问题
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