Given an integer array, find a subarray where the sum of numbers is zero. Your code should return the index of the first number and the index of the last number.
 Notice：
There is at least one subarray that it's sum equals to zero.
Example
Given [-3, 1, 2, -3, 4], return [0, 2] or [1, 3].
### 思路 ###
   + 常规解法从第一个元素开始遍历直到结尾，依次缩短subarray长度寻找结果。时间复杂度O(n*n),不需要额外空间。
   + prefix sum 
 令 PrefixSum[i] = A[0] + A[1] + ... A[i - 1], PrefixSum[0] = 0 易知构造 PrefixSum 耗费 O(n) 时间和 O(n) 空间 如需计算子数组从下标i到下标j之间的所有数之和 则有 Sum(i~j) = PrefixSum[j + 1] - PrefixSum[i]。
   + 找出 Sum[i] = Sum[j] 即可。
   + 使用hashtable作为数据结构。注意subarray的起始点是hash[sum]+1 而不是hash[sum]
 
```python
import copy
class Solution:
    """
    @param: nums: A list of integers
    @return: A list of integers includes the index of the first number and the index of the last number
    """
    def subarraySum(self, nums):
        # write your code here
        if not nums:
            return []
        hash = {}
        sum = 0
        result = []
        for i in range(0, len(nums)):
            sum += nums[i]
            if sum == 0:
                return [0,i]
            if sum in hash:
                hash[sum] = i
            else:
                result = [hash[sum]+1, i]
                break
        return result
```
### maximum subarray ###
   + 使用prefix sum
   + 注意以下图示的切换时机
```python
     /maxSum  
    /      /maxSum
 ///minSum/ ///////
         /
        /minSum
```
```python
class Solution:
    """
    @param: nums: A list of integers
    @return: A integer indicate the sum of max subarray
    """
    def maxSubArray(self, nums):
        # write your code here
        if not nums:
            return 0
        sum = 0
        maxSum = nums[0]
        minSum = 0
        for i in range(len(nums)):
            sum += nums[i]
            if sum - minSum > maxSum:
                maxSum = sum - minSum
            if sum < minSum:
                minSum = sum
        return maxSum
```
### Subarray Sum Closet ###
+ 依然是presum，之后需要排序，找出相邻节点最小差值。
```python
import sys
class Solution:
    """
    @param: nums: A list of integers
    @return: A list of integers includes the index of the first number and the index of the last number
    """
    def subarraySumClosest(self, nums):
        if not nums:
            return []
        if len(nums) == 1:
            return [0,0]
        # write your code here
        minVal = sys.maxsize
        prefixSum = list()
        hash = {}
        resuls = []
        sum = 0
        for i in range(len(nums)):
            sum += nums[i]
            prefixSum.append(sum)
            if sum in hash:
                return [hash[sum]+1, i]
            else:
                hash[sum] = i
        prefixSum.sort()
        for i in range(len(nums)-1):
            if abs(prefixSum[i+1] - prefixSum[i]) < minVal:
                minVal = abs(prefixSum[i+1] - prefixSum[i])
                if hash[prefixSum[i+1]] > hash[prefixSum[i]]:
                    result = [hash[prefixSum[i]]+1, hash[prefixSum[i+1]]]
                else:
                    result = [hash[prefixSum[i+1]]+1, hash[prefixSum[i]]]
        return result
```