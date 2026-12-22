## Assignment #D: 2026-12-03 月考

*Updated: 2026-12-03 (GMT+8)*  
*完成学生：<mark>李佳颖，药学院</mark>*



>要求：每个题目包含：**解题思路**（可选）、**源代码**、**Accepted 截图**、**预估耗时**（可选）。
>



## 1. 题目

### E28699 买水果

计数 · 排序 · 贪心, http://cs101.openjudge.cn/practice/28699/       |

思路：



代码

```python
from collections import  Counter
n,m=map(int,input().split())
p=list(map(int,input().split()))
f=list(input() for i in range(m))
p.sort()
c=Counter(f)
cc=list(sorted(c.values(),key=lambda x:-x))
v=0
for i,j in zip(p,cc):
    v+=i*j

u=0
for i,j in zip(reversed(p),cc):
    u+=i*j
print(v,u)
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1368" height="830" alt="image" src="https://github.com/user-attachments/assets/d4bd5dcd-b5f5-495d-afb1-9ab93e36b34d" />





### E30085 纪念品分组

排序 · 双指针贪心, http://cs101.openjudge.cn/practice/30085/

思路：



代码

```python
w=int(input())
n=int(input())
i=0
j=n-1
p=list(int(input()) for _ in range(n))
p.sort()
g=0
while i<j:
    if p[i]+p[j]<=w:
        i+=1
        j-=1
    else:
        j-=1
    g+=1
if i==j:
    g+=1
print(g)
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1502" height="954" alt="image" src="https://github.com/user-attachments/assets/bfa3f2d2-11e8-4c6d-9493-764f437533ec" />





### M30442 上课赶时间

枚举 · 一遍扫描, http://cs101.openjudge.cn/practice/30442/

思路：



代码

```python
import sys

data = list(map(int, sys.stdin.buffer.read().split()))
t = data[0]
pos = 1
ans = []

for _ in range(t):
    n = data[pos]
    pos += 1
    a = data[pos:pos + n]
    pos += n

    total = sum(abs(a[i] - a[i + 1]) for i in range(n - 1))
    best = total  # 至多删除一个，也可以不删

    # 删除首元素或尾元素
    best = min(best, total - abs(a[0] - a[1]))
    best = min(best, total - abs(a[-2] - a[-1]))

    # 删除中间元素
    for i in range(1, n - 1):
        removed = abs(a[i - 1] - a[i]) + abs(a[i] - a[i + 1])
        added = abs(a[i - 1] - a[i + 1])
        best = min(best, total - removed + added)

    ans.append(str(best))

print("\n".join(ans))
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="830" height="122" alt="image" src="https://github.com/user-attachments/assets/3c9ceb4e-7a75-4adf-b8b1-fbe721c7b429" />





### M28970 预测赢家

区间 DP · 博弈（递归 → 记忆化 → 填表）,  http://cs101.openjudge.cn/practice/28970/

思路：



代码

```python
import sys

data = list(map(int, sys.stdin.buffer.read().split()))
t = data[0]
pos = 1
answers = []

for _ in range(t):
    m = data[pos]
    pos += 1
    nums = data[pos:pos + m]
    pos += m

    # dp[i] 表示区间 nums[i..j] 的最大分差
    dp = nums[:]

    for length in range(2, m + 1):
        for i in range(m - length + 1):
            j = i + length - 1
            dp[i] = max(nums[i] - dp[i + 1],
                        nums[j] - dp[i])

    answers.append("true" if dp[0] >= 0 else "false")

print("\n".join(answers))
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1560" height="840" alt="image" src="https://github.com/user-attachments/assets/2b9e1af6-b898-4493-8f80-5b37fb7f58d9" />





### M30220 星际贸易航线

网格 DP · 加一维状态, http://cs101.openjudge.cn/practice/30220/

思路：



代码

```python
import sys

def solve():
    data = list(map(int, sys.stdin.buffer.read().split()))
    n, m = data[0], data[1]
    grid = [data[2 + i * m: 2 + (i + 1) * m] for i in range(n)]

   
    unused = [[None] * m for _ in range(n)] 
    used = [[None] * m for _ in range(n)]   

    for i in range(n):
        for j in range(m):
            x = grid[i][j]

            if i == 0 and j == 0:
                unused[i][j] = x
               
                if x < 0:
                    used[i][j] = -x
                continue

            prev_unused = []
            prev_used = []

            if i > 0:
                if unused[i - 1][j] is not None:
                    prev_unused.append(unused[i - 1][j])
                if used[i - 1][j] is not None:
                    prev_used.append(used[i - 1][j])

            if j > 0:
                if unused[i][j - 1] is not None:
                    prev_unused.append(unused[i][j - 1])
                if used[i][j - 1] is not None:
                    prev_used.append(used[i][j - 1])

            if prev_unused:
                best = max(prev_unused)
                unused[i][j] = best + x

               
                if x < 0:
                    used[i][j] = best - x

            if prev_used:
                best = max(prev_used)
                candidate = best + x
                if used[i][j] is None or candidate > used[i][j]:
                    used[i][j] = candidate

    print(used[n - 1][m - 1])

if __name__ == "__main__":
    solve()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1504" height="1060" alt="image" src="https://github.com/user-attachments/assets/a8d6d33b-6783-4acf-9baf-e4a06912fd6e" />





### T27307 大佬相助

0-1 背包建模（最小代价“凑够”容量）, http://cs101.openjudge.cn/practice/27307/

思路：



代码

```python
import sys

data = list(map(int, sys.stdin.buffer.read().split()))
n = data[0]
hp = data[1:1 + n]
times = data[1 + n:1 + 2 * n]

# dp[x] = 至少完成 x 只怪时，小 A 的最小生命值消耗
dp = [float("inf")] * (n + 1)
dp[0] = 0

for h, t in zip(hp, times):
    contribution = t + 1
    for x in range(n, -1, -1):
        new_x = min(n, x + contribution)
        dp[new_x] = min(dp[new_x], dp[x] + h)

print(dp[n])
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1326" height="946" alt="image" src="https://github.com/user-attachments/assets/5ab7f4bd-8a0c-4130-a2d6-024419b311b2" />





## 2. 学习总结和收获

<mark>如果作业题目简单，有否额外练习题目，比如：OJ“计概2026fall每日选做”、CF、LeetCode、洛谷等网站题目。</mark>



