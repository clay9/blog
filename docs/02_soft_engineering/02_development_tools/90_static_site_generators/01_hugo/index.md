+++
title = "Hugo"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

## 前言 {#前言}

记录blog好处很多, 却也增加了使用者的难度, 比如要理解html,css等. 同时,外在的表现往往会导致重心偏移, 过多追求外在的东西, 忽略了记录blog的初衷. <br/>
因此, 我们需要一个工具来帮助我们搭建blog. 这样, 我们就可以专注于文章知识本身, 不用关系其他的技术细节. <br/>

当下(2026/11) 比较流行的工具是静态网站生成器. 而Hugo 是静态网站生成器中, 比较热门的. <br/>
Hugo 可以将markdown 语言转为html, 并且有丰富的主题外观, 使我们可以专注文章本身. <br/>

---


## 优势 {#优势}

静态网站生成器功能都比较接近, 选择Hugo 的原因只要有: <br/>

1.  有丰富的主题 <br/>
2.  与Github action 结合比较好, 无须在本地搭建Hugo 运行环境 <br/>

---


## 使用 {#使用}

Hugo 的配置非常简单, 可以参考[config.toml](https://github.com/clay9/clay9.github.io/blob/master/config.toml) <br/>
Github action的配置, 可以参考[gh-pages.yml](https://github.com/clay9/clay9.github.io/blob/master/.github/workflows/gh-pages.yml) <br/>

Hugo 执行流程是把content目录下的markdown文件 转换为静态的html文件 <br/>
所以我们可以在Hugo 执行之前, 进行自己的操作. 比如把org 文件生成为markdown 文件. <br/>
同样的, 我们也可以在Hugo 执行之后, 把自己的html文件放到content目录 <br/>

<div class="hint">

我们只需要维护blog 文件, 执行流程交给Github Action <br/>

</div>

---


## 概念 {#概念}

---


### Menu、Section 与 Bundle {#menu-section-与-bundle}

|         | desc                                          |
|---------|-----------------------------------------------|
| menu    | top navigation (所有文章&vert;分类&vert;标签&vert;关于) |
| section | post&vert;docs&vert;menu等                    |
| bundle  | 文件资源的管理方式, 只能是index.md 或 \_index.md |

---


## 主题: Book theme {#主题-book-theme}

Hugo book theme 的file-tree-menu (这里的file-tree-menu 不是上面的menu) <br/>

```text
Content
|-- viwe
|   |-- 01_page    // weight 属性只影响自身节点在view 中的排序
|   |-- 02_page
|   `-- _index.org // view 信息显示
|-- 03_page        // weight 属性只影响自身节点在Content 中的排序
|-- 04_page
`-- _index         // Hugo Book 的简介显示
```

<div class="hint">

当前版本v0.16.0 有bug: 如果assets/icons 中的svg 图片是多path 的, 会导致编译失败 <br/>

</div>

---


## Q &amp; A {#q-and-a}

---


### 自定义域名 {#自定义域名}

实现子域名www.test.com 与 test.com均可访问 <br/>

1.  Hugo 配置文件 <br/>
    
    ```text
    baseURL = "https://www.test.com"
    ```
2.  Github 配置 <br/>
    在根目录下新增static/CNAM 文件, 其内容为域名: <br/>
    
    ```text
    www.test.com
    ```
3.  名服务商配置 <br/>
    
    1.  [test.com 绑定教程](https://help.github.com/articles/using-a-custom-domain-with-github-pages/) <br/>
        建议指向Github 的A记录 <br/>
    2.  [www.test.com 绑定教程](https://help.github.com/articles/using-a-custom-domain-with-github-pages/) <br/>
        指向clay9.github.io 的CNAME即可 <br/>
    
    {{< figure src="record.png" >}} <br/>

---


### 空行 {#空行}

默认的空行没有截断, 导致下面的内容会输出为: AAABBB <br/>

```text
AAAA
BBB
```

解决方案有下面两种: <br/>

1.  配置 Hugo Markdown 解析器 <br/>
    Hugo 默认Markdown 解析器是goldmark, 配置解析器 <br/>
    ```toml
    [markup.goldmark.renderer]
    hardWraps = true
    ```
2.  配置ox-hugo. ox-hugo 使用org-export 的部分配置, 可以配置为: <br/>
    ```emacs-lisp
    (setq org-export-preserve-breaks t)
    ```

<div class="hint">

两种方案选一个即可, 推荐配置ox-hugo <br/>

</div>

---


### 无法发布今天的blog {#无法发布今天的blog}

buildFuture: hugo <br/>
date导致的发布时间问题. 与github(美国时间)有时差, 导致发布的贴子无法立刻查看. <br/>

date的本意是 创作时间. <br/>
但是publishData为空的时候, 猜测使用了date时间. <br/>
而date又有时差, 导致帖子无法立刻被查看. <br/>

解决方案: 使用带有buildFuture 的命令 <br/>

```shell
hugo --minify --buildFuture
```

