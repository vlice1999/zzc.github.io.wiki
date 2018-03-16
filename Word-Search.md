## 题目描述
Given a 2D board and a word, find if the word exists in the grid. 
The word can be constructed from letters of sequentially adjacent cell, where "adjacent" cells are those horizontally or vertically neighboring. The same letter cell may not be used more than once. 
相同的元素被使用不可能超过一次。。。。。。
```
For example,
Given board = 
[
  ['A','B','C','E'],
  ['S','F','C','S'],
  ['A','D','E','E']
]
word = "ABCCED", -> returns true,
word = "SEE", -> returns true,
word = "ABCB", -> returns false.
```
## 解题思路
回溯的方法，标记刚刚遍历的相同元素，然后删除字符串第一位，如果Word变为“”，返回True
## Python(261ms)
```python
class Solution(object):
    def dfc(self,board,word,i,j,row,col):
        if len(word)==0:
            return True
        else:
            if i>0 and board[i-1][j]==word[0]:
                tem=board[i][j]
                board[i][j]="."
                if self.dfc(board,word[1:],i-1,j,row,col):
                    return True
                board[i][j]=tem
            if j>0 and board[i][j-1]==word[0]:
                tem=board[i][j]
                board[i][j]='.'
                if self.dfc(board,word[1:],i,j-1,row,col):
                    return True
                board[i][j]=tem
            if i<row-1 and board[i+1][j]==word[0]:
                tem=board[i][j]
                board[i][j]="."
                if self.dfc(board,word[1:],i+1,j,row,col):
                    return True
                board[i][j]=tem
            if j<col-1 and board[i][j+1]==word[0]:
                tem=board[i][j]
                board[i][j]="."
                if self.dfc(board,word[1:],i,j+1,row,col):
                    return True
                board[i][j]=tem
            return False
                                    
    def exist(self, board, word):
        """
        :type board: List[List[str]]
        :type word: str
        :rtype: bool
        """
        row=len(board)
        flag=False
        if row==0:
            return False
        col=len(board[0])
        if col==0:
            return False
        for i in range(row):
            for j in range(col):
                if word[0]==board[i][j]:
                    if self.dfc(board,word[1:],i,j,row,col):
                        return True
        return False
```
