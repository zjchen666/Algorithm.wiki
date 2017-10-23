## Combination 组合 ##
   1. 遍历的index是当前位置。
   2. 遍历的出口是target == 0.
```python
import copy
class Solution:
    """
    @param: candidates: A list of integers
    @param: target: An integer
    @return: A list of lists of integers
    """
    def combinationSum(self, candidates, target):
        # write your code here
        if candidates is None:
            return []
        if candidates == []:
            return [[]]
        results = list()
        stack = list()
        candidates.sort()
        self.dfs(0, stack, candidates, results, target)
        return results

    def dfs(self, index, stack, nums, results, target):
        if target == 0:
            results.append(copy.copy(stack))
            return
        if target > 0:
            for i in range(index, len(nums)): 
                stack.append(nums[i])
                target -= nums[i]
                # index 是自己
                self.dfs(i, stack, nums, results, target)
                target += nums[i]
                stack.pop()
```