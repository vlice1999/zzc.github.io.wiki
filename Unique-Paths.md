## 题目描述
A robot is located at the top-left corner of a m x n grid (marked 'Start' in the diagram below).
The robot can only move either down or right at any point in time. The robot is trying to reach the bottom-right corner of the grid (marked 'Finish' in the diagram below).
How many possible unique paths are there?
从一个n*m的数组的左上角到右下角有多少种不同的走法（当然，只能走下或走上）
## 题目分析
看见这个题，就想到了高中数学。于是用了原汁原味的排列组合的解法。
## 解题思路
因为要走的总路数total是固定的，而且每次向下走和向右走的步数也是固定的。所以只需要得知在总路数中向下走或向右走有多少组合方式就好了。
## Python代码(30ms)
```
class Solution(object):
    def uniquePaths(self, m, n):
        """
        :type m: int
        :type n: int
        :rtype: int
        """
        total=m+n-2
        re=1
        i=1
        while(i<m):
            re*=total
            re/=i
            total-=1
            i+=1
        return re
```
