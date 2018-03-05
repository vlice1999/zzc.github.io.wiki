## 题目描述
A Tic-Tac-Toe board is given as a string array board. Return True if and only if it is possible to reach this board position during the course of a valid tic-tac-toe game.
The board is a 3 x 3 array, and consists of characters " ", "X", and "O".  The " " character represents an empty square.
Here are the rules of Tic-Tac-Toe:
Players take turns placing characters into empty squares (" ").
The first player always places "X" characters, while the second player always places "O" characters.
"X" and "O" characters are always placed into empty squares, never filled ones.
The game ends when there are 3 of the same (non-empty) character filling any row, column, or diagonal.
The game also ends if all squares are non-empty.
No more moves can be played if the game is over.
通俗讲的“圈叉游戏”，其中“X”现行，判断给出的3*3列表是否合理。
## 题目分析
①“X”的数目不会少于“O”②当“X”赢得时候比“O”数目多一③“O”赢得时候和“X”的数目相等④只允许出现“三点成线”出现一次
## 解题思路
①判断“X”“O”的总数是否合理②判断“X”“O”赢得时候的数目是否合理
## Python代码(37ms)
```
class Solution(object):    
    def validTicTacToe(self, board):
        """
        :type board: List[str]
        :rtype: bool
        """
        x=0
        o=0
        for i in range(3): 
            for j in range(3):
                if board[i][j]=='X':
                    x+=1
                if board[i][j]=='O':
                    o+=1
        n=x-o
        if o>x or x-o>1: #判断总数是否合理
            return False
        num=0
        for i in range(3): #计算每行每列"X""O"成线的个数
            if board[i].count('X')==3:
                if n==1:
                    num+=1
                else:
                    return False
            if board[i].count('O')==3:
                if n==0:
                    num+=1
                else:
                    return False
            x=0
            o=0
            for j in range(3):
                if board[j][i]=='X':
                    x+=1
                if board[j][i]=='O':
                    o+=1
                if x==3 or o==3:
                    num+=1
        if board[0][0]==board[1][1]==board[2][2]=='X' or board[2][0]==board[1][1]==board[0][2]=='X': #检查对角线的"X"
            if n==1: #判断"X""O"数量的差值是否合理
                num+=1
            else:
                return False
        if board[0][0]==board[1][1]==board[2][2]=='O' or board[2][0]==board[1][1]==board[0][2]=='O':
            if n==0:
                    num+=1
            else:
                return False
        if num>1:
            return False
        else:
            return True
```
