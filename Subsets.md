## 求子集(subset) ##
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
```

## 求子集去重（SubsetII） ##
   1. 在每次循环的时候去重.
   2. sort nums[] if necessary.
   3. 不要再循环外update marked[]. 
```python
import copy
class Solution:
    """
    @param: nums: A set of numbers.
    @return: A list of lists. All valid subsets.
    """
    def subsetsWithDup(self, nums):
        # write your code here
        if nums is None:
            return []
        if nums == []:
            return [[]]
        results = list()
        stack = list()
        nums.sort()
        self.dfs(0, stack, nums, results)
        return results
    
    def dfs(self, index, stack, nums, results):
        marked = set()
        results.append(copy.copy(stack))
        if index == len(nums):
            return
        for i in range(index, len(nums)):
            if nums[i] not in marked:
                marked.add(nums[i])
            else: 
                continue
            stack.append(nums[i])
            self.dfs(i+1, stack, nums, results)
            stack.pop()
```