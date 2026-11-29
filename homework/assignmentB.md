## Assignment #B: Greedy、动态规划

*Updated: 2026-11-17 (GMT+8)*  
*完成学生：<mark>李佳颖、药学院</mark>*



>要求：每个题目包含：**解题思路**（可选）、**源代码**、**Accepted 截图**、**预估耗时**（可选）。
>



## 1. 题目

### LuoguP1255 数楼梯

dp, bfs, https://www.luogu.com.cn/problem/P1255

思路：



代码

```python
n=int(input())
num=[0]*5001
num[0]=0
num[1]=1
num[2]=2
for i in range(3,len(num)):    
num[i]=num[i-1]+num[i-2]
print(num[n])
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="2130" height="1028" alt="image" src="https://github.com/user-attachments/assets/0f57993e-3da4-4ff0-87d1-44f15ab2e5c2" />





### M28906:数的划分

dfs, dp, http://cs101.openjudge.cn/practice/28906

思路：



代码

```python
def count_partitions(n, k, min_part=1):
    if k == 1:
        return int(n >= min_part)
    #结束时返回一
#每一个位置都重建ways记录当前不同选择产生的方法数
    ways = 0
    # 每份至少 min_part，并为剩余的份数留出足够的数（随即加定序）
    for x in range(min_part, n // k + 1):
        ways += count_partitions(n - x, k - 1, x)

    return ways
#return给前面的分支

n, k = map(int, input().split())
print(count_partitions(n, k))
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1936" height="886" alt="image" src="https://github.com/user-attachments/assets/43dc1c12-ce0a-4701-8a9f-51700ffd8dbf" />





### 27528: 跳台阶

dp, http://cs101.openjudge.cn/practice/27528/

思路：



代码

```python
n, capacity = map(int, input().split())
values 
= list(map(int, input().split()))
weights 
= list(map(int, input().split()))

# dp[c] 表示容量为 c 时能获得的最大价值
dp 
= [0] * (capacity + 1)

for i in range(n):
    # 倒序更新，保证每件物品最多选一次
    for c in range(capacity, weights[i] - 1, -1):
        #到目前为止选这个物品和不选这个物品哪个价值更大
        #保持前面物品组出来的最大价值vs在前面的物品中进行筛选选出余量组成
        dp
[c] = max(dp[c], dp[c - weights[i]] + values[i])
#每次遍历得到目前物品的最大价值组成
print(dp[capacity])
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1686" height="1044" alt="image" src="https://github.com/user-attachments/assets/50790e8c-73b6-41fd-b33b-1e6574cd336a" />





### M23421:《算法图解》小偷背包问题

dp, http://cs101.openjudge.cn/pctbook/M23421/

思路：



代码

```python
def f(n):
    if n == 0:
        return 1
    ways
=0
    for i in range(1,n+1):
        ways
+=f(n-i)
    return
 ways
n
=int(input())
print(f(n))


```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1086" height="862" alt="image" src="https://github.com/user-attachments/assets/c146801f-fce1-4c80-a881-27273d6d9788" />





### M5.最长回文子串

dp, two pointers, string, https://leetcode.cn/problems/longest-palindromic-substring/

思路：



代码

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        
        best = ""

        for i in range(len(s)):
            for j in range(len(s), i, -1):
                part = s[i:j]

                if part == part[::-1]:
                    if len(part) > len(best):
                        best = part
                    break

        return best
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1758" height="504" alt="image" src="https://github.com/user-attachments/assets/e2393f12-968f-48b0-a07a-cd136205cdc8" />





### T02287: Tian Ji -- The Horse Racing

greedy, dfs http://cs101.openjudge.cn/pctbook/T02287

思路：



代码

```python
while True:
    n 
= int(input())
    if n == 0:
        break

    tian 
= list(map(int, input().split()))
    king 
= list(map(int, input().split()))

    tian
.sort()
    king
.sort()

    tian_slow 
= king_slow = 0
    tian_fast 
= king_fast = n - 1
    money 
= 0

    while tian_slow <= tian_fast:
        if tian[tian_fast] > king[king_fast]:
            # 田忌最快马赢齐王最快马
            money 
+= 200
            tian_fast 
-= 1
            king_fast 
-= 1

        elif tian[tian_slow] > king[king_slow]:
            # 田忌最慢马赢齐王最慢马
            money 
+= 200
            tian_slow 
+= 1
            king_slow 
+= 1

        elif tian[tian_slow] < king[king_fast]:
            # 用田忌最慢马消耗齐王最快马，输一场
            money 
-= 200
            tian_slow 
+= 1
            king_fast 
-= 1

        else:
            # 两匹最慢马速度相同，平局
            tian_slow 
+= 1
            king_slow 
+= 1

    print(money)
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1354" height="876" alt="image" src="https://github.com/user-attachments/assets/c71be4a0-dbca-4f72-9386-98ea872a7df9" />





## 2. 学习总结和收获

<mark>如果作业题目简单，有否额外练习题目，比如：OJ“计概2026fall每日选做”、CF、LeetCode、洛谷等网站题目。</mark>



