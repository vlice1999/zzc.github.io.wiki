## 题目描述
Given a m x n matrix, if an element is 0, set its entire row and column to 0. Do it in place. 
click to show follow up.
Follow up: 
Did you use extra space?
A straight forward solution using O(mn) space is probably a bad idea.
A simple improvement uses O(m + n) space, but still not the best solution.
Could you devise a constant space solution? 
如果矩阵中含有元素0，将其所在行与所在列赋值0
## 解题思路
设置了两个数组，用于存放0元素所在的行标和列标，然后再遍历一次矩阵，将其所在行与列设为0.
## C++(104ms)
```cpp
class Solution {
public:
    void setZeroes(vector<vector<int>>& matrix) {
        int row=0,col=0;
        int tem_row[200],tem_col[200];
        row=matrix.size();
        col=matrix[0].size();
        for(int i=0;i<200;i++)
            tem_row[i]=tem_col[i]=1;
        for(int i=0;i<row;i++)
            for(int j=0;j<col;j++)
                if (matrix[i][j]==0)tem_row[i]=tem_col[j]=0;
        for(int i=0;i<row;i++){
            if(tem_row[i]==0)
                for(int k=0;k<col;k++)matrix[i][k]=0;
            else
                for(int j=0;j<col;j++)
                    if(tem_col[j]==0)matrix[i][j]=0;
        }
    }
};
```
## Python(192ms)
```python
class Solution(object):
    def setZeroes(self, matrix):
        """
        :type matrix: List[List[int]]
        :rtype: void Do not return anything, modify matrix in-place instead.
        """
        tem_col=[]
        tem_row=[]
        row=len(matrix)
        col=len(matrix[0])
        for i in range(row):
            for j in range(col):
                if matrix[i][j]==0:
                    tem_col.append(j)
                    tem_row.append(i)
        for i in range(row):
            if i in tem_row:
                matrix[i]=[0]*col
            else:
                for j in range(col):
                    if j in tem_col:
                        matrix[i][j]=0
```
