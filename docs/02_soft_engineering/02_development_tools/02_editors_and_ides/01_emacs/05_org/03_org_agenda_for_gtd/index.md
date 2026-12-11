+++
title = "org for GTD"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 3
bookCollapseSection = false
+++

## 需求分析 {#需求分析}

`所有的设计都是基于需求的`. <br/>
GTD 管理的是task 和project. (详见[GTD说明]({{< relref "09_gtd" >}})) <br/>

task 是非常小的任务, 符合GTD流程, 同时可以被GTD可视化展示 <br/>
project 表明了项目的层级结构, 可以被GTD可视化展示, 但自身不符合GTD流程 <br/>

<div class="hint">

GTD流程: capture -&gt; refile -&gt; archive -&gt;review <br/>
GTD可视化展示指 可以在org agenda中显示 <br/>

</div>

<div class="hint">

Project 自身应该描述项目的层级结构. 比如: <br/>

,\* Project 我的项目 <br/>
,\*\* 阶段1 最小可运行环境 <br/>
,\*\*\* 网络通信 <br/>
,\*\*\*\* Server <br/>
,\*\*\*\* Client <br/>
,\*\*\* 日志模块 <br/>
,\*\* 阶段2 <br/>
,\*\* 阶段3 <br/>

</div>

当前需求: <br/>

1.  有哪些task <br/>
    -   [X] 他们的四象限: 紧急&amp;&amp;重要 <br/>
    -   [X] 工作量预估 <br/>
    -   [-] 如果是Project下的tasks <br/>
        -   [X] 归属于哪个Project <br/>
        -   [ ] 关联性 A task可能与B, C相关联 <br/>
2.  当前正在处理的任务 <br/>
    尽可能的关注当前, 忽略其他 <br/>
3.  当某个task进行时, 快速capture我的想法, 并且自动refile <br/>
4.  看到自己花费的时间 <br/>
    -   [X] 一天,一周都做了什么 <br/>
    -   [X] 某个project/task总共花费的时间 <br/>

---


## 文件的设计 {#文件的设计}

每个大型Project 应该单独一个file. 比如qygame.org <br/>

```text
gtd
\_ gtd_common         // 通用gtd流程文件
   \_ inbox.org       // 收集箱
   \_ task.org        // 任务清单
   \_ archive.org     // 归档文件
\_ gtd
   \__ qygame.org     // qygame project file
```

gtd_common中保存的是一些通用的 Project 和 Task <br/>

| file        | desc                |
|-------------|---------------------|
| inbox.org   | 不区分时间,场景, 灵光一闪即可扔进去 |
| task.org    | 任务清单            |
| archive.org | 归档文件            |

---


## TODO的设计 {#todo的设计}

TODO 不是执行单元, 只是代表了task的状态. <br/>
允许TODO task 下还有子TODO subTask <br/>

| key      | desc   |
|----------|--------|
| TODO     | 等待自己处理 |
| WAITTING | 等待他人完成 |
| PROJECT  | 项目   |
| DONE     | 完成   |
| CANCEL   | 取消   |

---


## TAGS的设计 {#tags的设计}

四象限使用proirity来区分; <br/>
TAGS为之后快速查找使用 <br/>

---


## Effort的设计 {#effort的设计}

effort是自己对某个task工作量的预估. <br/>
与task完成时的clock-sum-time比对, 可以更好的进行分析. <br/>

为了方便的effort, 这里只在两处设计了提示: <br/>

1.  capture的时候, 可以输入effort. 当然为了快速capture, 这里允许输入0跳过 <br/>
2.  clock-in的时候, 如果item effort还是0, 则会要求进行评估 <br/>
3.  更改task的todo state为TODO, WAITTING, PROJECT的时候, 如果effort还是0, 则会要求进行评估 <br/>

---


## clock的设计 {#clock的设计}

org的clock已经非常好用了. 这里只是修改了clock 的显示样式 <br/>

---


## GTD workflow {#gtd-workflow}

1.  caputre <br/>
    org capture 已经非常好用了, 不需要改动 <br/>
2.  refile <br/>
    因为org caputre的设计, 实际上这里没必要再使用refile了 <br/>
3.  archive <br/>
    现在方案: <br/>
    对于task.org, archive 到archive.org <br/>
    对于project file, 由project自己管理 <br/>

---


## GTD 可视化 {#gtd-可视化}

使用org agent来负责GTD可视化. 当前主要需求: <br/>

1.  查看各种代办事项 <br/>
    -   今天的和未来的 (org-agenda-view) <br/>
    -   TODO的 (org-next-view) <br/>
    -   inbox中的 (org-inbox-view) <br/>
2.  统计信息 <br/>
    -   以time为视角的统计, 比如今天或这周做了哪些TODO或PROJECT <br/>
        org clock report (day/week/month/year) <br/>
    -   以PROJECT为视角的统计. 比如统计emacs PROJECT花费的时间 <br/>
        org-project-view, org-archive-view 以及在特定PROJECT file中的org-colmun-view查看具体task <br/>

---


## 使用流程 {#使用流程}

```text
|
| capture with                                         add timestamp &&
| template       +---------+ auto refile   +---------+   auto refile     +---------+ archive       +---------+
+--------------->|  inbxo  |-------------->|next step|------------------>|  agenda |-------------->| archive |
|                +---+-----+               +---------+                   +---------+               +---------+
|                    |                                                                                  ^
|                    |                              archiv                                              |
|                    +----------------------------------------------------------------------------------+
|
```

1.  capture -&gt; inbox -&gt; auto refile <br/>
2.  在org-next-view buffer中添加timestamp可放到org-agenda-view; 或者直接执行archive操作 <br/>
3.  在org-agenda-view buffer中调用archive <br/>
4.  其实还有最后一步, 即把archive中的内容输出到blog中 <br/>

