## 主要思想 ##
   把字符串转换为hash值，这样把O（M*N）的复杂度转换为O（N）的时间复杂度。
   关键点为如何产生hash值并rolling
```python
class Solution:
    """
    @param: source: A source string
    @param: target: A target string
    @return: An integer as index
    """
    def strStr2(self, source, target):
        # write your code here
        if None == source or None == target:
            return -1
        if target == '':
            return 0
        m = len(target)
        n = len(source)
        SIZE = 100
        R = 33
        RM = 1

        for i in range(1, m):
            RM = RM * R
            RM = RM % SIZE

        pat_hash = self.hash(target)
        txt_hash = self.hash(source[0:m])
        if pat_hash == txt_hash and target == source[i:i+m]:
            return 0

        for i in range(n-m):
            #核心部分
            txt_hash = (txt_hash + 100 - RM*ord(source[i]) % SIZE)
            txt_hash = (txt_hash*R + ord(source[i+m])) % SIZE
            if (txt_hash == pat_hash) and target == source[i+1:i+1+m]:
                return i + 1
        return -1
        
    def hash(self, str):
        k = 0
        for i in range(len(str)):
            k = k*33 + ord(str[i])
            k = k%100
        return k
```