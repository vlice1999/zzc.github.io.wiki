## 题目描述
Follow up for "Remove Duplicates":
 What if duplicates are allowed at most twice?

For example,
 Given sorted array nums = [1,1,1,2,2,3], 

Your function should return length = 5, with the first five elements of nums being 1, 1, 2, 2 and 3. It doesn't matter what you leave beyond the new length. 
删除顺序数组中重复两次以上的元素
## 解题思路
判断每个元素是否与之前的元素相同，是的话，检查其后一个元素，如果相同就删去。
## Python(62ms)
```python
class Solution(object):
    def removeDuplicates(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        i=1
        while i<len(nums)-1:
            if nums[i]==nums[i-1]:
                j=i+1
                while j<len(nums):
                    if nums[j]==nums[i]:
                        del nums[j]
                    else:
                        break
            i+=1
```