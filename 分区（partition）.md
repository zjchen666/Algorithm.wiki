## Palindrome ##
### 关键点 ###
   + 如何判断 isPalindrome
   + python 截取字符串不包括上限：
     a = "abc"
     a[0:1] = "a"
     a[1:2] = "b"
     a[2:3] = "c"
     a[0:3] = "abc"
```python
import copy
class Solution:
    """
    @param: s: A string
    @return: A list of lists of string
    """
    def partition(self, s):
        # write your code here
        if s is None:
            return None
        if s == []:
            return [[]]
        partitions = list()
        stack = list()
        self.dfs(0, stack, s, partitions)
        return partitions
        
    def dfs(self, index, stack, s, partitions):
        if index == len(s):
            partitions.append(copy.copy(stack))
            return
        for i in range(index, len(s)):
            if self.isPalidrome(s[index:i+1]) == False:
                continue
            stack.append(s[index:i+1])
            self.dfs(i+1, stack, s, partitions)
            stack.pop()
    
    def isPalidrome(self, partition):
        i = 0
        j = len(partition) - 1
        while i <= j:
            if partition[i] != partition[j]:
                return False
            i += 1
            j -= 1
        return True
```