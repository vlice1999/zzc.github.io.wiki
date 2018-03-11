## 题目描述
Follow up for "Unique Paths":
Now consider if some obstacles are added to the grids. How many unique paths would there be?
An obstacle and empty space is marked as 1 and 0 respectively in the grid.

和Unique Paths一样，只不过这次的矩阵有了障碍物“1”，必须绕开才行。
## 解题思路
这次排列组合就不大好用了，于是一开始采用了递归的方式，检测左边与上边哪条路可走，不可走的话就让他停止，能到达起点结果+1.
```
class Solution(object):
    def isPath(self,nums,row,col):
        if row==0 and col==0 and nums[0][0]!=1:
            Solution.re+=1
        if row>0 and nums[row][col]!=1:
            self.isPath(nums,row-1,col)
        if col>0 and nums[row][col]!=1:
            self.isPath(nums,row,col-1)
    def uniquePathsWithObstacles(self, obstacleGrid):
        """
        :type obstacleGrid: List[List[int]]
        :rtype: int
        """
        Solution.re=0
        row=len(obstacleGrid)-1
        col=len(obstacleGrid[0])-1
        self.isPath(obstacleGrid,row,col)
        return Solution.re
(Time Limit Exceeded)
```
思路不变，换成for循环后就过了。。。
## Python代码(44ms)
```
class Solution(object):
    def uniquePathsWithObstacles(self, obstacleGrid):
        """
        :type obstacleGrid: List[List[int]]
        :rtype: int
        """
        row=len(obstacleGrid)
        col=len(obstacleGrid[0])
        result=[[0]*col]*row
        for i in range(row):
            for j in range(col):
                if obstacleGrid[i][j]==1:
                    result[i][j]=0
                else:
                    if i==0 and j==0:
                        result[i][j]=1
                    elif i==0:
                        result[i][j]=result[i][j-1]
                    elif j==0:
                        result[i][j]=result[i-1][j]
                    else:
                        result[i][j]=result[i-1][j]+result[i][j-1]
        
        return result[row-1][col-1]
```
