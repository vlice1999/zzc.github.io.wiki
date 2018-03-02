# combination-sum-I
## 题目描述
Given a set of candidate numbers (C) (without duplicates) and a target number (T), find all unique combinations in C where the candidate numbers sums to T. 
The same repeated number may be chosen from C unlimited number of times. 
Note:
All numbers (including target) will be positive integers.
The solution set must not contain duplicate combinations.
给出一个不重复数组(C)，和一个目标数字(T)。同一个数字可以重复使用。找出在C中所有的数字和为T的数组。
注意：
所有的数字都为正数
解决方案不重复
## 题目分析
C数组中没有重复元素，所以不需要考虑结果中会有重复元素。
## 解题思路
①尽可能遍历到每一种可能的组合。②当组合的和大于目标值时就停止，和等于目标值时记录组合，小于目标值时重复操作。
## Python(195ms)
```
class Solution(object):
    def backtracking(self,candidates,target,start,val): 
        if target==0:
            Solution.result.append(val)
        else:
            for i in range(start,len(candidates)): 
                if target<0: 
                    break
                self.backtracking(candidates,target-candidates[i],i,val+[candidates[i]])
                
    def combinationSum(self, candidates, target):
        """
        :type candidates: List[int]
        :type target: int
        :rtype: List[List[int]]
        """
        Solution.result=[]
        self.backtracking(candidates,target,0,[])
        return Solution.result
```
# combination-sum-II
## 题目描述
Given a collection of candidate numbers (C) and a target number (T), find all unique combinations in C where the candidate numbers sums to T. 
Each number in C may only be used once in the combination. 
Note:
All numbers (including target) will be positive integers.
The solution set must not contain duplicate combinations.
和上面的题类似，不同之处在于C中有重复元素，而且每个元素都只能使用一次
## 题目分析
这个地方需要考虑结果中会出现重复的数组，还有每个元素只能使用一次。
## 解题思路
①尽可能遍历到每一种可能的组合。②这里需要考虑的是当前组合与当前元素的和与目标值的关系。
##Python(122ms)
```
class Solution(object):
    def backingtrack(self,target,candidates,val,start):
        if target==0 and val not in Solution.re:
            Solution.re.append(val)
        else:
            for i in range(start,len(candidates)):
                if target<candidates[i]: #避免重复使用元素
                    break
                self.backingtrack(target-candidates[i],candidates[1:],val+[candidates[i]],i) #需要弹出candidates第一个元素，避免重复运算

    def combinationSum2(self, candidates, target):
        """
        :type candidates: List[int]
        :type target: int
        :rtype: List[List[int]]
        """
        candidates.sort()
        Solution.re=[]
        self.backingtrack(target,candidates,[],0)
        return Solution.re
```
