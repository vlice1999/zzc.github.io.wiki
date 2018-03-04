## 题目描述
You are given an n x n 2D matrix representing an image.
Rotate the image by 90 degrees (clockwise).
Note:
You have to rotate the image in-place, which means you have to modify the input 2D matrix directly. DO NOT allocate another 2D matrix and do the rotation. 
在不申请额外空间的情况下使数字矩阵顺时针旋转90°
### Example
````
Given input matrix = 
[
  [1,2,3],
  [4,5,6],
  [7,8,9]
],

rotate the input matrix in-place such that it becomes:
[
  [7,4,1],
  [8,5,2],
  [9,6,3]
]
````
## 题目分析
首先需要考虑如何旋转90°比较方便。可以先将矩阵按主对角线对称交换，然后竖列对称交换，这样代码写起来比较方便。
## 解题思路
先对角线对称交换，然后竖列对称交换
## Python代码(40ms)
```
class Solution(object):
    def rotate(self, matrix):
        """
        :type matrix: List[List[int]]
        :rtype: void Do not return anything, modify matrix in-place instead.
        """
        l=len(matrix[0])
        for i in range(l): #以对角线为轴对称交换
            j=0
            for j in range(i):
                temp=matrix[i][j]
                matrix[i][j]=matrix[j][i]
                matrix[j][i]=temp
        for i in range(l): #竖列对称交换
            for j in range(l/2):
                temp=matrix[i][j]
                matrix[i][j]=matrix[i][l-j-1]
                matrix[i][l-j-1]=temp
```