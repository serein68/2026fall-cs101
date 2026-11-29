## Assignment #A: 并查集、区间合并

*Updated: 2026-11-10 (GMT+8)*  
*完成学生：<mark>李佳颖、药学院</mark>*



>要求：每个题目包含：**解题思路**（可选）、**源代码**、**Accepted 截图**、**预估耗时**（可选）。
>



## 1. 题目

### LC M435.无重叠区间

https://leetcode.cn/problems/non-overlapping-intervals/

思路：



代码

```python
class Solution:
2    def eraseOverlapIntervals(self, intervals: List[List[int]]) -> int:
3        intervals.sort(key=lambda x:x[1])
4        k=0
5        le=None
6        for s,e in intervals:
7            if le==None or s>=le:
8                k+=1
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="2774" height="960" alt="image" src="https://github.com/user-attachments/assets/a684ed49-3bf9-4179-8b2e-5c6d670ecab3" />





### M29947:校门外的树又来了

greedy, interval merging, stack, http://cs101.openjudge.cn/practice/29947/

思路：



代码

```python
l,m=map(int,input().split())
s=[list(map(int,input().split())) for _ in range(m)]
s.sort(key=lambda x:x[0])
length=0
i=0
while i<=len(s)-1:
    st=s[i][0]
    e=s[i][1]
    i+=1
    while i<len(s) and e>=s[i][0]:
        e=max(s[i][1],e)
        i+=1
    length+=(e-st+1)
print(l+1-length)  
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1454" height="874" alt="image" src="https://github.com/user-attachments/assets/1efeffa9-773f-4f0d-8a10-0d56d6564a19" />





### M02524:宗教信仰

dsu, http://cs101.openjudge.cn/pctbook/M02524/

思路：



代码

```python
import sys

def main():
    input = sys.stdin.buffer.readline
    output = []
    case_no = 1

    while True:
        line = input()
        if not line:
            break

        n, m = map(int, line.split())
        if n == 0 and m == 0:
            break

        parent = list(range(n + 1))
        size = [1] * (n + 1)

        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

        for _ in range(m):
            a, b = map(int, input().split())
            ra, rb = find(a), find(b)

            if ra != rb:
                if size[ra] < size[rb]:
                    ra, rb = rb, ra
                parent[rb] = ra
                size[ra] += size[rb]

        groups = sum(
            1 for student in range(1, n + 1)
            if find(student) == student
        )
        output.append(f"Case {case_no}: {groups}")
        case_no += 1

    sys.stdout.write("\n".join(output))

if __name__ == "__main__":
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1558" height="1292" alt="image" src="https://github.com/user-attachments/assets/91e7e510-8a96-438d-826a-38657eb1649c" />





### M01703:发现它，抓住它

dsu, http://cs101.openjudge.cn/practice/01703/

思路：



代码

```python
t=int(input())
for i in range(t):
    n,m=map(int,input().split())
    parent=list(range(2*(n+1)))
    size=[1]*(2*(n+1))
    def find(x):
        while x!=parent[x]:
            x=parent[x]
        return x
    def union(x,y):
        x=find(x)
        y=find(y)
        if x==y:
            return
        if size[x]>size[y]:
            x,y=y,x
        parent[x]=y
        size[y]+=size[x]
    for i in range(m):
        a,b,c=input().split()
        b=int(b)
        c=int(c)
        if a=="A":
            if find(b)==find(c):
                print("In the same gang.")
            elif find(b)==find(c+n):
                print("In different gangs.")
            else:
                print("Not sure yet.")
        else:
            union(b,c+n)
            union(c,b+n)
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1308" height="1314" alt="image" src="https://github.com/user-attachments/assets/b6a7146e-1698-42bc-8c8b-ea23a6bac0fa" />





### 189A.Cut Ribbon

brute force, dp, https://codeforces.com/problemset/problem/189/A

思路：



代码

```python
n, a, b, c = map(int, input().split())

dp = [-1] * (n + 1)
dp[0] = 0

for length in range(1, n + 1):
    for cut in (a, b, c):
        if length >= cut and dp[length - cut] != -1:
            dp[length] = max(dp[length], dp[length - cut] + 1)

print(dp[n])
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="2100" height="800" alt="image" src="https://github.com/user-attachments/assets/cfb53d63-6949-4994-be95-6f10f31a6f09" />





### TT01182:食物链

dsu扩展域, http://cs101.openjudge.cn/pctbook/T01182

思路：



代码

```python
import
 sys

def main():
    input 
= sys.stdin.buffer.
readline
    n
, k = map(int, input().split())

    parent 
= list(range(n + 1))
    rel 
= [0] * (n + 1)
    false_count 
= 0

    def find(x):
        if parent[x] != x:
            old_parent 
= parent[x]
            parent
[x] = find(old_parent)
            rel
[x] = (rel[x] + rel[old_parent]) % 3
        return parent[x]

    for _ in range(k):
        d
, x, y = map(int, input().split())

        # 编号越界，或“自己吃自己”
        if x < 1 or x > n or y < 1 or y > n or (d == 2 and x == y):
            false_count 
+= 1
            continue

        root_x 
= find(x)
        root_y 
= find(y)

        if root_x == root_y:
            
            expected 
= 0 if d == 1 else 1
            if (rel[x] - rel[y]) % 3 != expected:
                false_count 
+= 1
        else:
            parent
[root_x] =
 root_y
            
            rel
[root_x] = (rel[y] - rel[x] + (0 if d == 1 else 1)) % 3

    print(false_count)

if __name__ == "__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>
<img width="1302" height="926" alt="image" src="https://github.com/user-attachments/assets/727448da-edfd-485f-b263-63ae96b6802e" />





## 2. 学习总结和收获

<mark>如果作业题目简单，有否额外练习题目，比如：OJ“计概2026fall每日选做”、CF、LeetCode、洛谷等网站题目。</mark>



