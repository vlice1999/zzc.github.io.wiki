## 题目描述
Given two integers n and k, return all possible combinations of k numbers out of 1 ... n.
```
For example,
If n = 4 and k = 2, a solution is: 
[
  [2,4],
  [3,4],
  [2,3],
  [1,2],
  [1,3],
  [1,4],
]
``` 
## 解题思路
回溯算法，递归得到所有组合。
## Python(275ms)
```python
class Solution(object):
    def combine(self, n, k):
        """
        :type n: int
        :type k: int
        :rtype: List[List[int]]
        """
        Solution.re = []
        self.dfs(range(1, n + 1), k, [])
        return Solution.re

    def dfs(self, array, k,tem):
        if k > len(array):
            return
        if k == 0:
            Solution.re.append(tem)
        else:
            for i in range(len(array)):
                self.dfs(array[i + 1:], k - 1,tem + [array[i]])
```