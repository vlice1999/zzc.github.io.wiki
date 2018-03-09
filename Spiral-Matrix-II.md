## 题目描述
Given an integer n, generate a square matrix filled with elements from 1 to n2 in spiral order.
蛇形输出自然数（n*n）
### Example
```
Input n=3
Output 
[
 [ 1, 2, 3 ],
 [ 8, 9, 4 ],
 [ 7, 6, 5 ]
]
Input n=0
Output
[]
```
## 解题思路
①定义一个n*n的数组，赋值0
②蛇形向数组中添加自然数，并返回
## Python代码(42ms)
```
class Solution(object):
    def generateMatrix(self, n):
        """
        :type n: int
        :rtype: List[List[int]]
        """
        num=0
        re=[]
        for i in range(n):
            re.append([])
            for j in range(n):
                re[i].append(0)
        x=0
        while(x<n):
            i=x
            j=x
            #首行
            while(i<n):
                num+=1
                re[x][i]=num
                i+=1
            #右列
            j+=1
            while(j<n):
                num+=1
                re[j][n-1]=num
                j+=1
            #底行
            i=n-2
            while(i>=x):
                num+=1
                re[n-1][i]=num
                i-=1
            #左列
            j=n-2
            while(j>x):
                num+=1
                re[j][x]=num
                j-=1
            n-=1
            x+=1
        return re
```
