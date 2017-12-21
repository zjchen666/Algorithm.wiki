### XOR ###
 -  如果 a^b = c 则 a = b^c, 不用临时变量交换两个变量的值，a = a^b, b = a^b, a = a^b
 -  n^(n - 1) 可以除掉n最左边的 1
 -  n^n = 0, n^0 = n
 -  n^1s = ~n, n^(~n) = 1s. bit reverse, 和 1 异或可以把每一位取反。 0b0101 ^ 0b1111 = 0b1010
 
Maximum XOR of Two Numbers in an Array
Given a non-empty array of numbers, a0, a1, a2, … , an-1, where 0 ≤ ai < 231.
Find the maximum result of ai XOR aj, where 0 ≤ i, j < n.
Could you do this in O(n) runtime?

Example:
Input: [3, 10, 5, 25, 2, 8]
Output: 28
Explanation: The maximum result is 5 ^ 25 = 28.

## 解法 ##
 - brute force
 - 利用异或的性质 a^b = c, a = b^c. 把所有number的prefix诸位加到set里再试探是否有两个前缀能xor出当前最大值。
 - 创建trie tree， 再search每一个num的非，然后再求最大值。
    
```python
    def findMaximumXOR(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        max_val = 0
        mask = 0
        for i in xrange(31, -1, -1):
            mask |= 1 << i
            prefix = set()
            for num in nums:
                if num & mask not in prefix:
                    prefix.add(num & mask)
                    
            tmp = max_val | (1 << i)
            for num in prefix:
                if tmp^num in prefix:
                    max_val = tmp
        return max_val
```