### WordLadder II ###
Given two words (start and end), and a dictionary, find all shortest transformation sequence(s) from start to end, such that:

Only one letter can be changed at a time
Each intermediate word must exist in the dictionary
 Notice

All words have the same length.
All words contain only lowercase alphabetic characters.
Example:
Given:
start = "hit"
end = "cog"
dict = ["hot","dot","dog","lot","log"]
Return
  [
    ["hit","hot","dot","dog","cog"],
    ["hit","hot","lot","log","cog"]
  ]
## 思路 ##
  把endWord加到word list里面，先用BFS建立树，扫到endWord就退出，再用DFS搜索所有能够到达endWord的路径。
## 要点 ##
  + 如果每个word都比较一遍的话，算法复杂度为：n^2*w(word lenght).会超时TLE。见code I
  + 可用26个字母循环替换的方法优化算法。 算法复杂度为25*n*w。
  + 把wordlist 换成 hashset，不然会超时。
  + 每个word要在当前level扫描完成一起加入marked list。而不能找到一个加一个，这样的话同级的节点就不能添加。
  + 向queue添加的时候要判断是否有重，否侧会死循环。
  + 为什么BFS时候不需要判断level？ 因为最先到达endWord的路径会自动破坏其他更长的路径,如下图所示，endword: g会在c被加入队列之前就被marked了，因此无法生成更长的路径。
```python
      a
     /  \
    b    g
   /
  c
 /
g
```
```python
import copy
class Solution:
    """
    @param: start: a string
    @param: end: a string
    @param: dict: a set of string
    @return: a list of lists of string
    """
    def findLadders(self, start, end, wordDict):
        # write your code here
        if not dict or not start or not end:
            return []
        graph = dict()
        stack = list()
        results = list()
        dictionary = set()
        for i in wordDict:
            dictionary.add(i)
        dictionary.add(end)
        self.bfs(start, dictionary, graph)
        stack.append(start)
        self.dfs(start, end, stack,  graph, results)
        return results

    def bfs(self, start, dictionary, graph):
        queue = list()
        queue.append(start)
        marked = set()
        marked.add(start)
        while queue:
            nums = len(queue)
            for word in queue:
                marked.add(word)
            for i in range(nums):
                word = queue.pop()
                for c in 'abcdefghijklmnopqrstuvwxyz':
                    for i in range(len(start)):
                        if c != word[i]:
                            nextWord = word[:i] + c + word[i+1:]
                            if nextWord in dictionary and nextWord not in marked:
                                if None == graph.get(word):
                                    graph[word] = [nextWord]
                                else:
                                    graph[word].append(nextWord)
                                if nextWord not in queue:
                                    queue.insert(0, nextWord)

    def dfs(self, word, end, stack, graph, results):
        if word == end:
            results.append(copy.copy(stack))
            return

        if None != graph.get(word):
            for words in graph[word]:
                stack.append(words)
                self.dfs(words, end, stack, graph, results)
                stack.pop()

```

##  常规解法 ##
```python
import copy
class Solution(object):
    def findLadders(self, beginWord, endWord, wordList):
        if not dict or not beginWord or not endWord:
            return []
        if endWord not in wordList:
            return []
        graph = dict()
        stack = list()
        results = list()
        dictionary = set()
        for i in wordList:
            dictionary.add(i)
        self.bfs(beginWord, endWord, dictionary, graph)
        stack.append(beginWord)
        level = 1
        self.dfs(beginWord, endWord, stack, graph, results)
        return results

    def bfs(self, start, end, dictionary, graph):
        q = list()
        q.append(start)
        marked = set()
        marked.add(start)
        while q:
            nums = len(q)
            for string in q:
                marked.add(string)
            for i in range(nums):
                string = q.pop()
                for word in dictionary:
                    if word not in marked and self.oneLetterChange(string, word) == True:
                        if None == graph.get(string):
                            graph[string] = [word]
                        else:
                            graph[string].append(word)
                        if word not in q:
                            q.insert(0, word)

    def dfs(self, word, end, stack, graph, results):
        if word == end:
            results.append(copy.copy(stack))
            return
        if None != graph.get(word):
            for words in graph[word]:
                stack.append(words)
                self.dfs(words, end, stack, graph, results)
                stack.pop()

    def oneLetterChange(self, a, b):
        count = 0
        for i in range(len(a)):
            if a[i] != b[i] and count < 2:
                count += 1;
        if count == 1:
            return True
        else:
            return False
```