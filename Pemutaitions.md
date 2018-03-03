# Pemutations-I
## 题目描述
Given a collection of distinct numbers, return all possible permutations. 
给一组不重复的数字，返回所有可能的组合
## 题目分析
数字组合中没有重复的元素，不需要考虑结果中会出现重复元素。
## 解题思路
递归调用函数，弹出原列表当前所遍历的元素
````## Python(100ms)
class Solution(object):
    def dfc(self,nums,temp,l):
        if len(temp)==l:
            Solution.re.append(temp)
        else:
            for i in range(len(nums)):
                strs=nums[:i]+nums[i+1:] #弹出当前元素
                self.dfc(strs,temp+[nums[i]],l)
    
    def permute(self, nums):
        """
        :type nums: List[int]
        :rtype: List[List[int]]
        """
        Solution.re=[]
        self.dfc(nums,[],len(nums))
        return Solution.re
````
# Pemutations-II
## 题目描述
Given a collection of numbers that might contain duplicates, return all possible unique permutations. 
与上一题不一样的地方是给出数字中有重复元素
## 题目分析
需要考虑结果中是否有重复的元素
## Python(1878ms)
```
class Solution(object):
    def dfc(self,nums,temp,l):
        if len(temp)==l and temp not in Solution.re: #检查是否有重复元素
            Solution.re.append(temp)
        else:
            for i in range(len(nums)):
                strs=nums[:i]+nums[i+1:]
                self.dfc(strs,temp+[nums[i]],l)
    
    def permuteUnique(self, nums):
        """
        :type nums: List[int]
        :rtype: List[List[int]]
        """
        Solution.re=[]
        self.dfc(nums,[],len(nums))
        return Solution.re
```
