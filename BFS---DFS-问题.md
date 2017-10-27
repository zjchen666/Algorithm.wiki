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
