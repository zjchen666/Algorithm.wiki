> ### 全排序算法 (Permute) ###
   核心思想是交换，当前位置元素和之后的元素依次交换，并递归。
   
```python
    import copy
    class Solution:
    """
    @param: nums: A list of integers.
    @return: A list of permutations.
    """
    def permute(self, nums):
        # write your code here
        if nums is None:
            return []
        if nums == []:
            return [[]]
        nums.sort()
        results = list()
        self.dfs(0, nums, results)
        return results
        
    def dfs(self, index, nums, results):
        # 搜索到结尾，输出一个结果
        if index == len(nums):
            results.append(copy.copy(nums))
            return
        i = index
        while i < len(nums):
            self.switch(index, i, nums)
            self.dfs(index+1, nums, results)
            self.switch(i, index, nums)
            i += 1

    def switch(self, i, j, array):
        array[i], array[j] = array[j], array[i]
```
> ### 全排序去重 ###
   1. 每次递归调用都把已经交换过的元素添加到harsh table里， 如果已经存在，则不交换。
   2. 递归调用时，index + 1， 而不是iterator + 1.
   3. 去重时如果只是以是否和本元素相等做判断不可行，例如 1，2，1，2 会出现两次 2112。
```python
    import copy
    class Solution:
    """
    @param: nums: A list of integers.
    @return: A list of permutations.
    """
    def permute(self, nums):
        # write your code here
        if nums is None:
            return []
        if nums == []:
            return [[]]
        nums.sort()
        results = list()
        self.dfs(0, nums, results)
        return results
        
    def dfs(self, index, nums, results):
        # 搜索到结尾，输出一个结果
        if index == len(nums):
            results.append(copy.copy(nums))
            return
        i = index
        marked = set()
        while i < len(nums):
            if nums[i] not in marked:
                marked.add(nums[i])
                self.switch(index, i, nums)
                print(index, i, nums, marked)
                # 排列这里是 index + 1 而不是 i + 1. 不然会出现漏掉的情况。组合的话是 i + 1.见 subset
                self.dfs(index+1, nums, results)
                self.switch(i, index, nums)
            i += 1

    def switch(self, i, j, array):
        array[i], array[j] = array[j], array[i]
```