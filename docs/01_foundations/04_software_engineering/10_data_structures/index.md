+++
title = "数据结构"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 10
bookCollapseSection = false
+++

## 概述|总结 {#概述-总结}

---


### 什么是 {#什么是}

数据结构分为 <br/>

-   物理结构 <br/>
    即在内存中的结构. 有顺序存储(内存连续) 和 链式存储(内存可不连续) <br/>
-   逻辑结构 <br/>
    线性关系, 一对一, 一对多, 多对多 <br/>

---


### 逻辑结构 {#逻辑结构}

---


#### 线性关系 {#线性关系}

数组, 链表 <br/>
栈, 队列 <br/>

---


#### 一对一 {#一对一}

hash table <br/>

---


#### 一对多 {#一对多}

-   tree 树 <br/>
-   binary tree 二叉树 <br/>
-   search binary tree 搜索二叉树 <br/>
-   blance binary tree 平衡二叉树 <br/>
-   complet binary tree 完全二叉树 <br/>
-   堆 <br/>

| name                | 特征                                   | 备注 |
|---------------------|--------------------------------------|----|
| tree                |                                        |    |
| binary tree         | 1.任意节点 叶度 &lt;=2                 |    |
| search bianry tree  | 1.binary tree                          |    |
|                     | 2.任意节点 left-child, root, right-child有序 |    |
| blanced binary tree | 1.search binary tree                   |    |
|                     | 2.任意节点的 &lt;左树高度-右树高度&gt;  &lt;=1 |    |
| complet binary tree | 1.search tree                          |    |
|                     | 2.节点依次从左到右                     |    |

---


#### 多对多 {#多对多}

graph 图 <br/>

---


## 数据结构 {#数据结构}

| type        | type    | Access          | 查找            | 增加,删除       | 适用场景              | c++类型            |
|-------------|---------|-----------------|---------------|-------------|-------------------|------------------|
| array       | 1.数组  | O(1)            | O(n)            | O(n)            | 数据访问              | std::array         |
|             | 2.动态数组 |                 |                 |                 |                       | std::vector        |
| linked-list | 1.单链表 | O(n)            | O(n)            | O(1)            | 数据增删, 查找较少    | std::list          |
|             | 2.双链表 |                 |                 |                 |                       |                    |
|             | 3.循环链表 |                 |                 |                 |                       |                    |
| skip list   |         | O(n),Θ(logN)    | O(n),Θ(logN)    | O(n),Θ(logN)    | 介于array与linked list中间 |                    |
| stack       |         | O(n)            | O(n)            | O(1)            | LIFO 数据增删         | std::stack         |
| queue       | 1.队列  | O(n)            | O(n)            | O(1)            | FIFO 数据增删         | std::queue         |
|             | 2.双端队列 |                 |                 |                 |                       | std::deque         |
|             | 3.优先队列 |                 |                 |                 |                       |                    |
| hash        |         | N/A             | O(1)            | O(1)            | 数据查找              | std::unordered_map |
| tree        | 1.二叉查找树 | O(n),Θ(logN)    | O(n),Θ(logN)    | O(n),Θ(logN)    |                       | std::set           |
|             |         |                 |                 |                 |                       | std::map           |
|             | 2.平衡二叉树 |                 |                 |                 |                       |                    |
|             |         |                 |                 |                 |                       |                    |
|             | 3.红黑树 | O(logN),Θ(logN) | O(logN),Θ(logN) | O(logN),Θ(logN) |                       |                    |
| heap        | 1.最大堆 |                 |                 |                 |                       |                    |
|             | 2.最小堆 |                 |                 |                 |                       |                    |
|             |         |                 |                 |                 |                       |                    |
| graph       |         |                 |                 |                 |                       |                    |
| trie        |         |                 |                 |                 |                       |                    |

