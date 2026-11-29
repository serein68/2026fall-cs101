## Assignment #C: 动态规划

*Updated: 2026-11-24 (GMT+8)*  
*完成学生：<mark>李佳颖、药学院</mark>*



>要求：每个题目包含：**解题思路**（可选）、**源代码**、**Accepted 截图**、**预估耗时**（可选）。
>



## 1. 题目

### E118.杨辉三角

dp, https://leetcode.cn/problems/pascals-triangle/          |

思路：



代码

```python
class Solution:
    def generate(self, numRows: int) -> list[list[int]]:
        an=[[1]*k for k in range(1,numRows+1)]
        for i in range(2,numRows):
            for j in range(1,i):
                an[i][j]=an[i-1][j-1]+an[i-1][j]
        return an
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="2350" height="742" alt="image" src="https://github.com/user-attachments/assets/ca912100-f302-498d-a5ed-30061374abaf" />





### E368B. Sereja and Suffixes

data structures/dp, 1100, https://codeforces.com/problemset/problem/368/B

思路：



代码

```python
n, m = map(int, input().split())
a = list(map(int, input().split()))
queries = [int(input()) for _ in range(m)]

dp = [0] * (n + 1)
seen = set()

for i in range(n - 1, -1, -1):
    seen.add(a[i])
    dp[i + 1] = len(seen)  # dp[x] 表示从第 x 个元素到末尾的不同数个数

for x in queries:
    print(dp[x])
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="2456" height="636" alt="image" src="https://github.com/user-attachments/assets/5e9c2767-e956-409e-a37c-589999087056" />





### M279.完全平方数

dp, https://leetcode.cn/problems/perfect-squares/

思路：



代码

```python
import math
class Solution:
    def numSquares(self, n: int) -> int:
        dp=[float("inf")]*(n+1)
        dp[0]=0
        for i in range(1,n+1):
            for j in range(1, math.isqrt(i) + 1):
                square = j * j
                dp[i] = min(dp[i], dp[i - square] + 1)
        return(dp[n])
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

<img width="1476" height="782" alt="image" src="https://github.com/user-attachments/assets/bb56fbbc-188f-4010-aa85-010996243855" />




### M02945: 拦截导弹

dp, greedy http://cs101.openjudge.cn/pctbook/M02945

思路：



代码

```python
k = int(input())
a 
= list(map(int, input().split()))

dp 
= [1] *
 k

for i in range(k):
    for j in range(i):
        if a[j]>=a[i]:
            dp
[i] = max(dp[i], dp[j] + 1)

print(max(dp))
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1226" height="1170" alt="image" src="https://github.com/user-attachments/assets/058c8ca5-0a3a-41c0-b9e6-1b5a2aabffd7" />





### M01384: Piggy-Bank

dp, http://cs101.openjudge.cn/practice/01384/

思路：



代码

```python
t = int(input())

for _ in range(t):
    e
, f = map(int, input().split())
    n 
= int(input())

    coins 
= [tuple(map(int, input().split())) for _ in range(n)]
    target 
= f -
 e

    dp 
= [float("inf")] * (target + 1)
    dp
[0] = 0

    # 完全背包：每种硬币可以使用多次
    for value, weight in coins:
        for total_weight in range(weight, target + 1):
            dp
[total_weight] = min(
                dp
[total_weight],
                dp
[total_weight - weight] +
 value
            )

    if dp[target] == float("inf"):
        print("This is impossible.")
    else:
        print(f"The minimum amount of money in the piggy-bank is {dp[target]}.")
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

<img width="1664" height="998" alt="image" src="https://github.com/user-attachments/assets/fa1783e9-7018-4f8f-8ee2-58cbd9eaec05" />





### M02766: 最大子矩阵

dp, kadane, http://cs101.openjudge.cn/pctbook/M02766

思路：



代码

```python
import
 sys

data 
= list(map(int, sys.stdin.buffer.read().split()))
n 
= data[0]
nums 
= data[1:]

matrix 
= [nums[i * n:(i + 1) * n] for i in range(n)]

answer 
= float("-inf")

# 枚举子矩阵的上边界
for top in range(n):
    col_sum 
= [0] *
 n

    # 枚举下边界，逐行累加每一列
    for bottom in range(top, n):
        for col in range(n):
            col_sum
[col] += matrix[bottom][col]

        # 在 col_sum 中找和最大的连续区间
        current 
= col_sum[0]
        best 
= col_sum[0]

        for col in range(1, n):
            current 
= max(col_sum[col], current + col_sum[col])
            best 
= max(best, current)

        answer 
= max(answer, best)

print(answer)
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

<img width="1006" height="972" alt="image" src="https://github.com/user-attachments/assets/47f1e2a0-9130-45a8-b25f-3320a5409a4b" />





## 2. 学习总结和收获

<mark>如果作业题目简单，有否额外练习题目，比如：OJ“计概2026fall每日选做”、CF、LeetCode、洛谷等网站题目。</mark>



