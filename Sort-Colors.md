## 题目描述
Given an array with n objects colored red, white or blue, sort them so that objects of the same color are adjacent, with the colors in the order red, white and blue. 
Here, we will use the integers 0, 1, and 2 to represent the color red, white, and blue respectively. 
Note:
You are not suppose to use the library's sort function for this problem. 
## 题目分析
一个只含有0，1，2的无序数组，更改他们的位置使其有序，不能使用sort函数。
## 解题思路
用red,white,blue分别记录0,1,2的数量，然后更改nums数组的值
## C++代码(4ms)
```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int red=0,white=0,blue=0,len;
        len=nums.size();
        for(int i=0;i<len;i++){
            if(nums[i]==0)red++;
            if(nums[i]==1)white++;
            if(nums[i]==2)blue++;
        }
        for(int i=0;i<red;i++)nums[i]=0;
        for(int i=red;i<red+white;i++)nums[i]=1;
        for(int i=red+white;i<len;i++)nums[i]=2;
    }
};
```
## Python代码(57ms)
```python
class Solution(object):
    def sortColors(self, nums):
        """
        :type nums: List[int]
        :rtype: void Do not return anything, modify nums in-place instead.
        """
        red,white,blue,index=0,0,0,0
        L=len(nums)
        for index in range(L):
            if nums[index]==0:
                red+=1
            if nums[index]==1:
                white+=1
            if nums[index]==2:
                blue+=1
        for i in range(red):
            nums[i]=0
        for i in range(red,red+white):
            nums[i]=1
        for i in range(red+white,red+white+blue):
            nums[i]=2
```
