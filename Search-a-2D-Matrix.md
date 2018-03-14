# Search a 2D Matrix I
## 题目描述
Write an efficient algorithm that searches for a value in an m x n matrix. This matrix has the following properties:

Integers in each row are sorted from left to right.
The first integer of each row is greater than the last integer of the previous row.
写一个算法找出m*n的顺序矩阵中是否含有元素target。
For example
```
[
  [1,   3,  5,  7],
  [10, 11, 16, 20],
  [23, 30, 34, 50]
]
```
Given target = 3, return true.
## 题目分析
这个题可以看做一个顺序的一维矩阵，但不必去把他合并成一个矩阵再去搜索。首先找出target所在行数，再找其所在列。没有的话直接返回false就可以了。
## C++(12ms)
```cpp
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int row,col,trow;
        row=matrix.size();
        if(row==0)return false;
        col=matrix[0].size();
        trow=row-1;
        for(int i=1;i<row;i++)
            if(matrix[i-1][0]<=target&&target<matrix[i][0]){trow=i-1;break;}
        for(int j=0;j<col;j++)
            if(matrix[trow][j]==target)return true;
        return false;
    }
};
```
## Python(48ms)
```python
class Solution(object):
    def searchMatrix(self, matrix, target):
        """
        :type matrix: List[List[int]]
        :type target: int
        :rtype: bool
        """
        row=len(matrix)
        if row==0:
            return False
        col=len(matrix[0])
        trow=row-1
        for i in range(1,row):
            if matrix[i-1][0]<=target and matrix[i][0]>target:
                trow=i-1
                break;
        for i in range(col):
            if matrix[trow][i]==target:
                return True
        return False
```
# Search a 2D Matrix II
## 题目描述
类似上题，不过只每行是顺序的。
## 题目分析
找到target可能所在的行，再去搜索它可能所在的列。没有的话，进入下层循环。如果遇到首元素比目标值大的情况，结束。
## C++(300ms)
```cpp
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int row,col;
        row=matrix.size();
        if(row==0)return false;
        col=matrix[0].size();
        if(col==0)return false;
        for(int i=0;i<row;i++){
            //if(matrix[i][col-1]<target)continue;(加了这句话快了75ms)
            if(matrix[i][0]>target)return false;
            if(matrix[i][0]<=target&&target<=matrix[i][col-1]){
                for(int j=0;j<col;j++){
                    if(matrix[i][j]==target)return true;
                    if(matrix[i][j]>target)break;
                }
            }
        }
        return false;
    }
};
```
## Python(448ms)
```python
class Solution(object):
    def searchMatrix(self, matrix, target):
        """
        :type matrix: List[List[int]]
        :type target: int
        :rtype: bool
        """
        row=len(matrix)
        if row==0:
            return False
        col=len(matrix[0])
        if col==0:
            return False
        for i in range(row):
            #if matrix[i][col-1]<target:continue(快了40ms)
            if matrix[i][0]>target: return False
            if matrix[i][0]<=target and matrix[i][col-1]>=target:
                for j in range(col):
                    if matrix[i][j]>target:
                        break
                    if matrix[i][j]==target:
                        return True
        return False
```
第一个题的算法，运行时间短，第二个题的算法运行时间就很长了(*/ω＼*)