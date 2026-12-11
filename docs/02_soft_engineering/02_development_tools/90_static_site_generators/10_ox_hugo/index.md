+++
title = "ox-hugo"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 10
bookCollapseSection = false
+++

## 为什么需要ox-hugo {#为什么需要ox-hugo}

Hugo 虽然把org 作为一等内容格式, 但对org 的支持不够好. <br/>
Hugo 中org 解析器只有下面两种: <br/>

1.  Go-org <br/>
2.  Pandoc <br/>

Go-org 对org 支持不够好; <br/>
Hugo 使用 Pandoc, 需要进行额外配置. 未使用, 暂不评价. <br/>

而且Hugo 主题大部分只支持Markdown, 综上考虑, 这里引入ox-hugo. <br/>
通过ox-hugo 把org 转为markdown, 再使用Hugo <br/>

---


## ox-hugo 图片导出逻辑 {#ox-hugo-图片导出逻辑}

{{< figure src="ox-hugo-export.png" >}} <br/>

---


## ox-hugo ShortCode 导出逻辑 {#ox-hugo-shortcode-导出逻辑}

---


### Markdown 中的代码块与ShortCode 格式 {#markdown-中的代码块与shortcode-格式}

Hugo 和Hugo theme 中的ShortCode 就是Markdown 中的ShortCode. 主要有下面四类: <br/>

-   引用块 <br/>
    ```md
    > [!WARNING]      // > markdown 语法
    > 这里是警告内容
    ```
-   代码块: fenced code block <br/>
    ````md
    ```            // markdown 语法, 开始block
    content        // block 内容
    ```            // block 结束
    ````
-   单标签 <br/>
    ````md
    {{</* myshortcode */>}}
    ````
-   成对标签, 内容可被Markdown 继续解析 <br/>
    ````md
    {{%/* details */%}}
    ### 可被再解析
    {{%/* /details */%}}
    ````
-   成对标签, 内容不可被Markdown 继续解析 <br/>
    ````md
    {{</* columns */>}}
    {{</* tab "Tab1" */>}}Tab1 内容{{</* /tab */>}}
    {{</* tab "Tab2" */>}}Tab2 内容{{</* /tab */>}}
    {{</* /columns */>}}
    ````

---


### Org 中的ShortCode 格式 {#org-中的shortcode-格式}

ShortCode 在Org 中被叫做Block, 主要有: <br/>

-   文字类型的, 比如 `center`, `example`, `quote` 等 <br/>
-   代码类型的, 比如 `artist`, `C++`, `Emacs-Lisp`, `Mermaind` 等 <br/>
-   Html 类型的. 很少使用, 不介绍 <br/>
-   自定义类型 <br/>

---


### ox-hugo ShortCdoe 导出逻辑 {#ox-hugo-shortcdoe-导出逻辑}

---


#### Org 文字类型Block -&gt; Markdown {#org-文字类型block-markdown}

`example`, `quote` 后的参数会被ox-hugo 舍弃. <br/>
Org Block: <br/>

````org
#+begin_quote
content1
contet2
#+end_quote
````

Markdown: <br/>

````md
> content1
> content2
````

---


#### Org 代码类型Block -&gt; Markdown {#org-代码类型block-markdown}

`src` 后的参数支持有限, 除了代码类型、高亮行数之外, 大部分也会被ox-hugo 舍弃. <br/>
Org Block: <br/>

````org
#+begin_src sh
content
````

\#+end_src <br/>

Markdown: <br/>

````md
```sh
content
```
````

---


#### Org 自定义类型 -&gt; Markdown {#org-自定义类型-markdown}

这里的Org 自定义类型是为了匹配Markdown 中的单标签, 成对标签. <br/>

1.  单标签 <br/>
    不支持参数设置 <br/>
    Org: <br/>
    ````org
    #+begin_export hugo
    {{</* myshortcode */>}}
    #+end_export
    ````
    Markdown: <br/>
    ````md
    {{</* myshortcode */>}}
    ````
2.  成对标签, 内容可被Markdown 继续解析 <br/>
    参数需要通过 `#+attr_shortcode` 进行传递. <br/>
    `#+attr_shortcode` 支持named arg 和positional name. <br/>
    
    Org: <br/>
    ````org
    #+hugo_paired_shortcodes: %myshortcode
    
    #+attr_shortcode: argval1 "arg val 2"
    #+begin_myshortcode
    content
    #+end_myshortcode
    ````
    MarkDown: <br/>
    ````md
    {{%/* myshortcode argval1 "arg val 2" */%}}
    content
    {{%/* /myshortcode */%}}
    ````
3.  成对标签, 内部不可被Markdown 继续解析 <br/>
    Org: <br/>
    ````org
    #+hugo_paired_shortcodes: myshortcode
    
    #+attr_shortcode: :arg1 foo bar :arg2 color: red; text-align: center;
    #+begin_myshortcode
    content
    #+end_myshortcode
    ````
    MarkDown: <br/>
    ````md
    {{</* myshortcode arg1="foo bar" arg2="color:red; text-align: center;" */>}}
    content
    {{</* /myshortcode */>}}
    ````

---


## ShortCode {#shortcode}

---


### hugo 支持的shortcode {#hugo-支持的shortcode}

<https://gohugo.io/content-management/shortcodes/#shortcodes-without-markdown> <br/>

自身使用情况: <br/>

| shortcode     | 功能说明       | 使用情况     |
|---------------|------------|----------|
| ~~details~~   | 折叠内容块     | hugo book已支持 |
| ~~figure~~    | 图片展示       | org-mode自带 |
| ~~gist~~      | github gist 嵌入 | hugo已废弃   |
| ~~highlight~~ | 代码高亮       | org babel自带 |
| ~~instagram~~ | instagram嵌入  | 不使用       |
| ~~param~~     | 参数引用       | 没使用场景   |
| qr            | 生成二维码     |              |
| ~~ref~~       | 链接引用       | org-mode自带 |
| ~~relref~~    | 相对引用       | org-mode自带 |
| vimeo         | vimeo视频      |              |
| ~~X~~         | X链接          | 没使用场景   |
| youtube       | YouTube链接    |              |

---


### hugo book支持的代码块 {#hugo-book支持的代码块}

````text
如果代码块同时被 hugo解析器 与 hugo book支持, 应该是hugo book的会覆盖hugo解析器效果
````

<https://hugo-book-demo.netlify.app/docs/shortcodes/buttons/> <br/>

| shortcode  | 功能说明 | 使用情况        |
|------------|------|-------------|
| ~~button~~ | 按钮 | org-mode自带    |
| columns    | 列布局 |                 |
| details    | 折叠块 |                 |
| ~~hints~~  | 提示框 | 使用markdown 的引用块 |
| ~~images~~ | 图片 | org-mode自带    |
| mermaid    | 流程图 | org-mode自带    |
| steps      | 步骤框 |                 |
| tabs       | 选项卡 |                 |
| ~~katex~~  | 数学公式 | org mode自带    |

