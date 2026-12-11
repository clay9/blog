+++
title = "解题思路"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 10
bookCollapseSection = false
+++

## 解题思路 {#解题思路}

1.  分治 -- 有序数组 <br/>
2.  回溯 <br/>
3.  动态规划 -- 最优解 <br/>
4.  贪心 -- 最优解 <br/>
5.  \*滑动窗口 <br/>
6.  双指针 <br/>

---


## <span class="org-todo todo TODO">TODO</span> 滑动窗口 {#滑动窗口}

---


## 整数反转 {#整数反转}

1.  获得反转后的数字 <br/>
    获得数字低位 - 高位 <br/>
    
    123 % 10 = 3;  123 / 10 = 12 <br/>
    12 % 10 = 2;  12/ 10 = 1 <br/>
    1 % 10 = 1;  1 / 10 = 0 <br/>
    
    可以看出终止条件为 x = 0 <br/>
2.  获得符号 <br/>
    &gt; 0 ? + : - <br/>
3.  范围判断 <br/>
    拿到反转后的数字之后, 就是判断范围 <br/>
    3\*100 + 2\*10 + 1 结果是否在[-2^31, 2^31 -1] 中 <br/>

思路有了, 存储的结构体选择. <br/>
使用int[32] 即可. 但会导致浪费空间, 直接使用vector&lt;int&gt; <br/>

有必要获得符号吗? <br/>

1.  获取反转后的数字的话, 没必要使用符号 <br/>
    -1 + -2\*10 + -3\*100 = -321 <br/>
2.  判断结果是否在[-2^31, 2^31-1] <br/>
    之前如果是正的, 则判断max - 完后的结果是否 &gt; 0 <br/>
    
    正 - 正:  &gt; 0,表示在里面 <br/>
    
    负 - 负 <br/>
    -20 - (-1) = -19 还在区间 <br/>
    -20 - (-30) = 10 不在区间了 <br/>

看下来好像还是需要获取正负符号 <br/>

遇到的新问题, vec[i] \* dig 之后在int 中放不下了, 导致无法与INT_MAX 或 INT_MIN 进行比较 <br/>

刚刚看了一下, 之前的提交记录, 真的是wtf <br/>

改进: <br/>

1.  没必要使用vecor&lt;int&gt;进行存储, 因为每次循环中, 都可以继续累加 <br/>

ps: 看了官方题解, 才明白为什么只要校验 ans\*10 &gt; INT_MAX, 而不需要校验ans\*10 + dig &gt; INT_MAX <br/>

总结一下, 为什么思路差异这么大? <br/>

第一眼获取反转数字的方法是 把数字放到某个结构中保存, 然后再进行反转 <br/>
最优解的方法是 获取的时候,也进行了反转 <br/>

```text
放到vecotr<int> {3, 2, 1}
然后再对vecotr for循环, 反转数字
```

```text
123 -> 321
获取3, 可以放到ans=3
获取2, ans = ans * 10 + 2
获取1, ans = ans * 10 + 1
```

仔细想想确实是有蛛丝马迹的, 第一眼思路中获取的时候 /10,  反转的时候\*10. <br/>
这明显的关联, 表明两者可以同步进行 <br/>

---


## 字符串转换整数 {#字符串转换整数}

流程就是题目中描述的: <br/>

1.  舍弃空格 <br/>
2.  符号检查 <br/>
3.  转换 -- 终止条件 <br/>
4.  舍入: 额外条件判断 <br/>

程序internal state <br/>
q0 -- 空格判断 <br/>
q1 -- 符号检查 <br/>
q2 -- 跳过0 <br/>
q3 -- 转换 <br/>

_/ 伪代码 <br/>
int state = skip_space; <br/>
bool postive = true; <br/>
int ans; <br/>
for (auto &amp; v : s ) { <br/>
   /_ 跳过空格 <br/>
   if (state = skip_space) { <br/>
      if (v = ' ') continue; <br/>
      else state = symbol; <br/>
   } <br/>

// 判断符号 <br/>
if (state = symbol) { <br/>
   if (v = '-') postive = false; <br/>

   state = skip0; <br/>
   if (v = '-' || v = '+') continue; <br/>
} <br/>

// 跳过0 <br/>
if (state = skip0) { <br/>
    if (v = '0') continue; <br/>
    else state = translate <br/>
} <br/>

   // 读取数字 <br/>
   if (state = translate){ <br/>
       if (v &lt; '0' || v &gt; '9') break; <br/>
       else { <br/>
	  if (ans &gt; INT_MAX/10) return INT_MAX; <br/>
	  if (ans &lt; INT_MAX/10) return INT_MIN; <br/>
	  ans \*= 10; <br/>
	  ans += positve ? v - '0' : -(v - '0') <br/>
       } <br/>
   } <br/>
} <br/>

return ans; <br/>

这里遇到小坑了, 就是 <br/>
if (ans &gt; INT_MAX/10) return INT_MAX; <br/>
if (ans &lt; INT_MAX/10) return INT_MIN; <br/>

习惯性的被上次的题目整数反转影响了, 实际判断应该是 <br/>
ans \* 10 + dig &gt; INT_MAX -&gt; <br/>
ans &gt; (INT_MAX - dig) / 10 <br/>

ans \* 10 + dig &lt; INT_MIN -&gt; <br/>
ans &lt; (INT_MIN - dig) / 10 <br/>

考虑到越界问题, 完整的判断是 <br/>
if (postive &amp;&amp; ans &gt; (INT_MAX - dig) / 10) return INT_MAX; <br/>
if (!postive &amp;&amp; ans &lt; (INT_MIN - dig) / 10) return INT_MIN; <br/>

总结: <br/>

图灵机的internal state 非常适合处理这种多状态的问题, 而且简单易懂 <br/>

以前总以为解体思路就是 <br/>

1.  分治 <br/>
2.  回溯 <br/>
3.  DP <br/>
4.  贪心 <br/>
5.  滑动窗口 <br/>
6.  双指针 <br/>

但现在才发现并不是所有的题目都需要, 很多问题, 其实就是简单的图灵机问题, 使用基本的internal state 就可以了 <br/>

ps: turing 和 λ演算的blog 要快点补充完整 <br/>

---


## 盛最多水的容器 {#盛最多水的容器}

int[] 找出索引x,y. 使得 (y - x) \* min(int[x], int[y]) 最大 <br/>

暴力算法 <br/>
for(int x = 1; x &lt; size; ++x) <br/>
  for (int y = 0; y &lt; x; ++y) <br/>
     result = (y - x) \* min(int[y], int[x]); <br/>
     if (result &gt; max) max = result; <br/>

暴力算法时间复杂度为O(n^2). 需要简化 <br/>

读取第一个数字, <br/>
读取第二个数字, <br/>
继续读, 会有三种情况 <br/>

1.  舍弃第一个数字 <br/>
2.  舍弃第二个数字 <br/>
3.  不舍弃, 继续读 <br/>

例子: 1, 1, 6, 6, 1, 1, 1, 1, 1 <br/>
left 1 <br/>
right 1 <br/>

read 6: ans = 2, left 1, right 6 <br/>
read 6: ans = 6, left 6, right 6 <br/>
read 1: ans = 2 <br/>
read 1: ans= 3 <br/>
read 1: ans = 4 <br/>
read 1: ans = 5 <br/>
read 1: ans = 6 <br/>
read 1: ans = 7, left 6, right 1 <br/>

但是上面的方法好像是错误的, 因为没有考虑之前的. 这里还应该保留之前的数字num <br/>
map[length] = first_occur_index <br/>

找到map 中不小于当前int[i] 的数值. 同时参与比较. <br/>
但是这样 只是把对int[] 的遍历, 变更为了对map 的遍历, 没有实际改变. 所以算法不应该是这样的 <br/>

感觉还是滑动窗口相关, 甚至可能是典型应用 <br/>

看到题目中的提示2, 使用双指针 <br/>

int ans = 0; <br/>
int l = 0, r = height.size() - 1; <br/>

while(l != r){ <br/>
  int value = (r - l) \* std::min(height[r], height[l]); <br/>
  if (value &gt; ans) ans = value; <br/>

  if(height[l] &lt; height[r]) ++l; <br/>
  else --r; <br/>
} <br/>

return ans; <br/>

双指针疑问, 如果height[l] == height[r], 这里使用的把--r. 即把右指针往左靠拢, <br/>
是否与把左指针往右靠拢, 效果是一样的呢? <br/>

例子: 数组10 个数字(0, 9), 且int[0] == int[9] <br/>

会不会出现最大值在(2, 9) ? <br/>
不会 <br/>
因为int[0] = int[9]. 即使int[2] &gt; int[9], 但min[int2, int9] 还是int[9] <br/>

会不会出现在(2, 7) ? <br/>
如果出现在(2, 7), 说明min(2, 7) &gt; int[0]/int[9]. 说明后续指针变化的时候, l 也会改变, 所以不影响 <br/>

综上, 当l, r指针的数据一致的时候, 先改变l 或 r 都不会影响结果 <br/>

总结: <br/>

1.  为什么可以使用双指针, 符合了什么条件? <br/>
    
    因为可以舍弃最短的木板, 继续往前测试. 说白了就是有++l 或 --r 的判断条件. <br/>
    可以控制什么时候++l, 什么时候--r. <br/>

2.  为什么第一眼很难联想到双指针? <br/>
    
    思维习惯问题, 碰到题目的时候, 第一眼的想法是从左往右去思考. <br/>
    所以会想l=0, r=1. 然后继续往下去改变l 或 r. 也就变成了暴力破解 <br/>
    
    但仔细想想, 这个暴力破解(双循环) 还是和双指针有一定联系的, 比如都是在指定左右边界. <br/>
    不同在于暴力破解中 r 只是简单递增, l 也只是符合 l &lt; r 的判断条件; <br/>
    而双指针r, l 的判断条件, 则于int[l], int[r] 有关联, 不仅仅是 l &lt; r <br/>

3.  双指针可以把for for 循环简化为单层for 循环; <br/>
    有点像hash 算法, 把搜索中的for for 循环, 变为了单层for 循环 <br/>
    
    hash 算法是处理搜索的, <br/>
    双指针 ? <br/>

---


## 整数转罗马数字 {#整数转罗马数字}

回顾一下turing, <br/>

1.  无限长的纸带 <br/>
2.  读写头 <br/>
3.  内部状态 <br/>
4.  程序 table <br/>

对应在这个问题中 <br/>

1.  从低位开始 -&gt; 高位,  这样只需要循环一遍 <br/>

2.  internal state <br/>

q0: start <br/>
q1: 4, 9 开头  -&gt; 减法形式 <br/>
q2: [1, 3] -&gt; 连续n次 <br/>
q3: (4, 9) -&gt; 最大值 <br/>
q4: 0 -&gt; 跳过 <br/>

1.  bit 与 罗马数字的映射 <br/>

具体代码: <br/>

const string symbol[4][2] = { <br/>
   I, V, <br/>
   X, L, <br/>
   C, D, <br/>
   M <br/>
} <br/>

string ans; <br/>
int bit = 0; <br/>
while(val != 0) { <br/>
  temp = val % 10; // get low bit <br/>

if (temp = 4) { <br/>
ans = symbol[bit][0] + symbol[bit][1] + ans; <br/>

} else if (temp = 9) { <br/>
ans = symbol[bit][0] + symbol[bit+1][0] + ans; <br/>
} <br/>
else if (temp &gt;=1 &amp;&amp; temp &lt;= 3){ <br/>
for(int i = 0; i&lt; temp; i++){ <br/>
ans = symbol[bit][0] + ans; <br/>
} <br/>
} else if (temp &gt; 4 &amp;&amp; temp &lt; 9) { <br/>

while( temp != 0) { <br/>

if (temp &gt; 5) { <br/>
temp -= 5; <br/>
ans = symbol[bit][1] + ans; <br/>
} else { <br/>
temp -= 1; <br/>
ans = symbol[bit][0] + ans; <br/>
} <br/>
} <br/>

} else if (temp == 0) { <br/>
    ;  // do nothing <br/>
} <br/>

  val = val / 10; <br/>
  bit ++; <br/>
} <br/>

3999 <br/>
0, 9  I V <br/>
1, 9  X L <br/>
2, 9  C D <br/>
3, 3  M <br/>

官方解题思路是用罗马数字表示出所有数字 <br/>
然后循环, 直到输入的num 为0 <br/>

const pair&lt;int, string&gt; valueSymbols[] = { <br/>
  {1000, "M"}, <br/>
  {900,  "CM"}, <br/>
  {500,  "D"}, <br/>
  {400,  "CD"}, <br/>
  {100,  "C"}, <br/>
  {90,   "XC"}, <br/>
  {50,   "L"}, <br/>
  {40,   "XL"}, <br/>
  {10,   "X"}, <br/>
  {9,    "IX"}, <br/>
  {5,    "V"}, <br/>
  {4,    "IV"}, <br/>
  {1,    "I"}, <br/>
}; <br/>

总结: <br/>

为什么我第一时间想到的是 internal state? <br/>
是受了题目描述的影响, 题目描述中就是使用了分支描述 <br/>

官方题解更优. 官方题解是循环减去罗马数字的最大值, 直到num 为0; <br/>
而我的解题, 则是根据输入来使用不同的action ( 仔细想想, 确实只是输入, 还没有internal state) <br/>
我的解题更接近turing machine. 而官方解体是对题目进一步思考之后的结果 <br/>

