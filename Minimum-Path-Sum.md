## 题目描述
Given a m x n grid filled with non-negative numbers, find a path from top left to bottom right which minimizes the sum of all numbers along its path.
给一个m*n的矩阵，找出从头至尾数字和最小的路径，返回这个最小和。
## 题目分析
和之前做的机器人的题目类似，可以让每一个位置的点记录当前的最小值。因为a[i][j]+=min(a[i-1][j],a[i][j-1])，所以当前的位置就记录当前路径到此的最小值
## C++(10ms)
```cpp
class Solution {
public:
    int minPathSum(vector<vector<int>>& grid) {
        int row=0,col=0;
        row=grid.size();
        col=grid[0].size();
        for(int i=0;i<row;i++){
            for(int j=0;j<col;j++){
                if(i>0 && j>0)grid[i][j]+=min(grid[i-1][j],grid[i][j-1]);
                else if(i>0)
                    grid[i][j]+=grid[i-1][j];
                else
                    grid[i][j]+=grid[i][j-1];
            }
        }
        return grid[row-1][col-1];
    }
};
```
## Python(55ms)
```python
class Solution(object):
    def minPathSum(self, grid):
        """
        :type grid: List[List[int]]
        :rtype: int
        """
        row=len(grid)
        col=len(grid[0])
        for i in range(row):
            for j in range(col):
                if i>0 and j>0:
                    grid[i][j]+=min(grid[i-1][j],grid[i][j-1])
                elif i>0:
                    grid[i][j]+=grid[i-1][j]
                elif j>0:
                    grid[i][j]+=grid[i][j-1]
        
        return grid[row-1][col-1]
```
