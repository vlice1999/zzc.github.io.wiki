## 题目描述
Given an array of integers, every element appears three times except for one, which appears exactly once. Find that single one. 
一组数字中只有一个数字不重复，其余都重复三次
## 解题思路
先排序，再找与前后都不相同的数字。
## Python代码
```
class Solution(object):
    def singleNumber(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        nums.sort()
        print nums
        if len(nums)==1:
            return nums[0]
        if nums[0]!=nums[1]:
            return nums[0]
        if nums[len(nums)-1]!=nums[len(nums)-2]:
            return nums[len(nums)-1]
        i=1
        while i<len(nums)-1:
            if nums[i]!=nums[i-1] and nums[i]!=nums[i+1]:
                return nums[i]
            i+=1
```
