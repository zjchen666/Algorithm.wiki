## Combination 组合 ##
Given a set of candidate numbers (C) and a target number (T), find all unique combinations in C where the candidate numbers sums to T.

The same repeated number may be chosen from C unlimited number of times.

Notice：
All numbers (including target) will be positive integers.
Elements in a combination (a1, a2, … , ak) must be in non-descending order. (ie, a1 ≤ a2 ≤ … ≤ ak).
The solution set must not contain duplicate combinations.

Example：
Given candidate set [2,3,6,7] and target 7, a solution set is:
[7]
[2, 2, 3]

### 关键点 ###
   1. 遍历的index是当前位置。
   2. 遍历的出口是target == 0.
### 代码 ###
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
## Combination Sum2 ##
Given a collection of candidate numbers (C) and a target number (T), find all unique combinations in C where the candidate numbers sums to T.

Each number in C may only be used once in the combination.

Notice

All numbers (including target) will be positive integers.
Elements in a combination (a1, a2, … , ak) must be in non-descending order. (ie, a1 ≤ a2 ≤ … ≤ ak).
The solution set must not contain duplicate combinations.

Example：
Given candidate set [10,1,6,7,2,1,5] and target 8,

A solution set is:
[
  [1,7],
  [1,2,5],
  [2,6],
  [1,1,6]
]
### 关键点 ###
   1. 需要使用harsh set去重。
### 代码 ###
```python
import copy
class Solution:
    """
    @param: candidates: A list of integers
    @param: target: An integer
    @return: A list of lists of integers
    """
    def combinationSum2(self, num, target):
        # write your code here
        if num is None or num == []:
            return []
        results = list()
        stack = list()
        num.sort()
        self.dfs(0, stack, num, results, target)
        return results

    def dfs(self, index, stack, nums, results, target):
        if target == 0:
            results.append(copy.copy(stack))
            return
        if target > 0:
            marked = set() 
            for i in range(index, len(nums)):
                if nums[i] not in marked:
                    marked.add(nums[i])
                else:
                    continue
                stack.append(nums[i])
                target -= nums[i]
                self.dfs(i+1, stack, nums, results, target)
                target += nums[i]
                stack.pop()
```