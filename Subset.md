## 求子集 ##
   1. 递归循环搜索。
   2. 使用deep copy输出结果。 
   3. 递归退出条件是到达最后一个元素。
   4. 函数调用，参数要对上。
```python
   import copy
   def subset(self, nums):
       if nums is None:
            return []
       if nums == []:
            return [[]]
       results = list()
       stack = list()
       nums.sort()
       self.dfs(0, stack, nums, results)
       return results

   def dfs(self, index, stack, nums, results)：
       results.append(copy.copy(stack))
       if index == len(nums):
           return
       i = index
       while i < len(nums): 
           stack.append(nums[i])
           self.dfs(i+1, stack, nums, results)
           stack.pop()
           i += 1