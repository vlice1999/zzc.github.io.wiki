## 题目描述
Given a collection of intervals, merge all overlapping intervals.
给定一组区间，合并所有重叠的区间。
Example
```
①Given [1,3],[2,6],[8,10],
return [1,6],[8,10]. 
②Give [1,4][1,4]
return [1,4]
③Give []
return []
④Give [0,3],[1,2]
return [0,3]
```
## 解题思路
先将Intervals列表按start排序，然后主要分为四种情况（如以上Example）
①intervals[i].end<intervals[i+1].start and intervals[i].end=<intervals[i+1].end
②intervals[i].end<intervasl[i+1].start and intervals[i].end>intervals[i+1].end
③空列表④
## Python代码(75ms)
```
# Definition for an interval.
# class Interval(object):
#     def __init__(self, s=0, e=0):
#         self.start = s
#         self.end = e

class Solution(object):
    def merge(self, intervals):
        """
        :type intervals: List[Interval]
        :rtype: List[Interval]
        """
        l=len(intervals)
        if l==0 or l==1: 
            return intervals
        #排序
        intervals.sort(key = lambda x: x.start)
        #不断更新re列表              
        re=[intervals[0]]
        i=1
        while i<l:
            L=len(re)
            if intervals[i].start<=re[L-1].end:
                if intervals[i].end>=re[L-1].end:
                    re[L-1].end=intervals[i].end
            else:
                re.append(intervals[i])
            i+=1
        #返回re 
        return re
```