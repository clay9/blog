+++
title = "Emacs"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 1
bookCollapseSection = true
+++

## Emacs 优势 {#emacs-优势}

1.  统一的环境. 可以在Emacs 中处理所有编辑, 不需要来回切换不同的软件 <br/>
2.  可定制性非常高. 可以通过Emacs lisp 实现任意想法 <br/>

---


## 简述 {#简述}

---


### emacs配置 {#emacs配置}

emacs配置可大致划分如下 <br/>

-   emacs作为程序的基本配置 <br/>
-   text editor &amp;&amp; completion <br/>
-   prog editor <br/>
-   org &amp;&amp; gtd <br/>
-   键位设置 <br/>

---


## 基本配置 {#基本配置}

emacs作为程序的基本配置 <br/>

-   themes <br/>
-   ui界面显示 <br/>
    -   frame <br/>
    -   window <br/>
-   font <br/>
-   file <br/>
    -   recentf files <br/>
    -   buffers <br/>
    -   sessions <br/>

---


## text editor {#text-editor}

文本编辑器是emacs最原始, 最纯粹, 最重要的功能. <br/>
大部分配置都是在处理该项, 使其更符合个人习惯. <br/>
配置繁琐, 但不复杂 <br/>

---


### show {#show}

text editor最基本的配置, 文本在buffer中显示的样子. <br/>
比如行号, break-line, column indicator等 <br/>

---


### move-and-kill {#move-and-kill}

即是text editor, 也是emacs最基础的操作. <br/>
delete, kill, yank, select. 这是emacs中最基础的操作 <br/>

---


### hide-show {#hide-show}

hide, show 方便控制sexp的显示隐藏 <br/>

---


## completion {#completion}

text editor的配置使我们可以高效的编辑文本. <br/>
而completion则可以使emacs更聪明的理解我们的动作. <br/>

emacs有非常多的completion前端和后端, 也有前后端大杂烩. <br/>
没必要都了解, 选一个常用的即可. <br/>

completion流程: <br/>
complete根据我们动作提供候选者 -&gt; 前端显示候选者 -&gt; 我们选择合适的候选 <br/>
流程本身非常简单, 涉及到的package也很少, 比较复杂的是候选者的提供, 而这个不需要我们自己去做. <br/>
现在的方案 (<span class="timestamp-wrapper"><span class="timestamp">[2023-11-01 Wed]</span></span>): <br/>
consult提供候选, vertico &amp;&amp; corfu作为前端显示, marginalia补充候选者信息, orderless过滤候选者. <br/>
embark提供对候选者的操作. <br/>

几个package提供了功能的最小合集, 且与emacs兼容性良好. 因此不再建议使用helm等大杂烩包 <br/>
其他一些package也是在提供候选, 比如yasnippet, eglot, copilot等. 因为针对的场景不同, 暂时不在这里介绍 <br/>

---


## prog editor {#prog-editor}

emacs可以配置为优秀的IDE. 而且因为定制性强, 配置的IDE更能符合个人的工作流程. <br/>
合格的IDE需要有以下功能: 编辑, 编译, 调试, ~~发布~~ <br/>

emacs内置了lsp client: eglot. 而且eglot与错误处理flymake搭配良好. <br/>
eglot可以把lsp server中的错误信息给到flymake, completion信息给到corfu(实际是给到emacs completion通用接口), symbol信息给到xerf <br/>

---


## 键位设置 {#键位设置}

---


### 原则 {#原则}

1.  尽量保留默认常用快捷键 <br/>
2.  不同mode, 尽量使用相似的快捷键 <br/>

---


### 前缀快捷键 {#前缀快捷键}

| key | desc                           |
|-----|--------------------------------|
| C-s | 通用快捷键(与mode无关的 or 所有mode都会使用的) |
| C-j | mode自身快捷键                 |
| C-d | 项目相关快捷键                 |
| C-r | tool 快捷键                    |

---


### tty keys {#tty-keys}

| step                          | remap                             |
|-------------------------------|-----------------------------------|
| tty(console)                  | 物理code =&gt; Sequences Event code |
| emacs: input-decode-map       | Sequences Event code =&gt; 第一层转换 |
| emacs: local-function-key-map | 第一层转换 =&gt; emacs可识别的    |
| emacs : global-set-key等      | eamcs可识别的 =&gt; function      |

由于tty(console)对于有些key(比如C-backspace)等未作Sequences Event code. <br/>
所以其(C-backspace)的表现和backspace可能是一样的. <br/>
第一步, 先在console中对需要的key 设定Sequences Event code. <br/>

第二部, 在emacs的input-decode-map中将这些Sequences Event code映射为我们的按键 <br/>
详见[init-tty-keys.el](https://github.com/clay9/emacs.d/blob/master/lisp/init-tty-keys.el) <br/>

---


### Ctrl {#ctrl}

sdf <br/>

| key | command             | desc        |
|-----|---------------------|-------------|
| a   | beging-of-line      |             |
| b   | back-of-char        |             |
| c   |                     | Prefix      |
| d   | c-d                 | self-Prefix |
| e   | end-of-line         |             |
| f   | forward-of-char     |             |
| g   | quit                |             |
| h   |                     | Prefix      |
| i   |                     | Tab         |
| j   |                     | self-Prefix |
| k   | kill                |             |
| l   | recenter-top-bottom |             |
| m   |                     | Enter       |
| n   | forward line        |             |
| o   | open-line           |             |
| p   | backward line       |             |
| q   |                     |             |
| r   |                     | self-Prefix |
| s   |                     | self-Prefix |
| t   |                     |             |
| u   | universal-argument  |             |
| v   | scroll buffer       |             |
| w   | kill/kill-save      |             |
| x   |                     | Prefix      |
| y   | yank                |             |
| z   |                     |             |

