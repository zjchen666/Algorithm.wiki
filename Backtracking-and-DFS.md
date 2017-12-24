## 模版 ##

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

## 二维数组backtracking按行搜索 ##
N-Queen 问题
```python
class Solution(object):
    def solveNQueens(self, n):
        """
        :type n: int
        :rtype: List[List[str]]
        """
        results = []
        column = [0 for i in range(n)]
        
        self.place(0, column, n, results)
        return results
        
    def place(self, row, column, n, results):
        if row == n:
            #print column
            self.output(n, column, results)
            return
            
        for i in range(n):
            column[row] = i
            if True == self.validate(row, column):
                self.place(row+1, column, n, results)

    def validate(self, row, column):
        for i in range(row):
            if (column[i] == column[row]) or (abs(column[i] - column[row]) == abs(i - row)):
                return False
        return True
    
    def output(self, n, column, results):
        result = []
        for i in range(n):
            row = ["." for j in range(n)]
            row[column[i]] = "Q"
            result.append("".join(row))
        results.append(result)
```