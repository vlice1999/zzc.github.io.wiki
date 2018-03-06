## 题目描述
Given an array of non-negative integers, you are initially positioned at the first index of the array. 
Each element in the array represents your maximum jump length at that position. 
Determine if you are able to reach the last index. 
给出一组数字，每个下标对应的数字代表它一次所能走的最大步数，判断这组数字是否能够从头走到尾。
### Example
```
A = [2,3,1,1,4], return true. 
A = [3,2,1,0,4], return false. 
```
## 题目分析
判断走的最大长度是否大于数组长度，如果大于等于的话正确，否则错误
## 解题思路
一开始直接用了递归，结果报错“RuntimeError: maximum recursion depth exceeded”，超出了Python的最大递归限度(999次)。在网上查找以后，发现了一种神奇的算法————贪心算法。通过不断找局部最优的方式找到全局最优解，不断缩小问题的规模。
## Python代码(48ms)
```
class Solution(object):
    def canJump(self, nums):
        """
        :type nums: List[int]
        :rtype: bool
        """
        L=len(nums)
        step=nums[0] #当前能到达的最长长度
        if L==1: #只有一个元素返回True
            return True
        for i in range(1,L):
            if step<i: #遇到nums[x]=0的情况，而且不能跳过（即所能走的最大长度达不到当前的位置），返回False
                return False
            step=max(step,nums[i]+i) #判断当前所能走的最大长度
            if step>=L-1: #最大长度比数组长度长或者相等，返回True
                return True
```
## 解题感悟
通过这个题发现自己要学的东西实在太多，解题的常用算法还没有认识全更别提全部熟练使用。接下来应该将已经使用过的算法总结一下，并且不断学习新的算法。加油ヾ(◍°∇°◍)ﾉﾞ