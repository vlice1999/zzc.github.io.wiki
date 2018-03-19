## 题目描述
Given a binary tree and a sum, find all root-to-leaf paths where each path's sum equals the given sum. 
```
For example:
Given the below binary tree and sum = 22, 
              5
             / \
            4   8
           /   / \
          11  13  4
         /  \    / \
        7    2  5   1
return
[
   [5,4,11,2],
   [5,8,4,5]
]
```
## 解题思路
从顶部开始向下遍历，当到达底部并正好和等于sum时记录下这一路径。
## Python(83ms)
```python
# Definition for a binary tree node.
# class TreeNode(object):
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None

class Solution(object):
    def search(self,node,target,tem):
        if node==None:
            return
        if target==node.val and node.left==None and node.right==None:
            tem+=[node.val]
            Solution.re.append(tem)
            return 
        else:
            if node!=None:
                self.search(node.left,target-node.val,tem+[node.val])
                self.search(node.right,target-node.val,tem+[node.val])
            if node.left==None and node.right==None:
                return 
    def pathSum(self, root, sum):
        """
        :type root: TreeNode
        :type sum: int
        :rtype: List[List[int]]
        """
        Solution.re=[]
        self.search(root,sum,[])
        return Solution.re
```
