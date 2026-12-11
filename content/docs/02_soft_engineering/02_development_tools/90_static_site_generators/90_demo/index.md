+++
title = "demo"
draft = false
weight = 90
bookCollapseSection = false
+++

org 经过ox-hugo, hugo, hugo book 后效果演示. <br/>
这里根据[org mode官方文档](https://orgmode.org/manual/)的顺序进行演示 <br/>


## Document Structure {#document-structure}

---


### Headlines {#headlines}

content <br/>

---


#### Third level heading 01 {#third-level-heading-01}

third level content <br/>

---


#### Third level heading 02 {#third-level-heading-02}

---


### Plain Lists {#plain-lists}

---


#### Unordered list {#unordered-list}

start with "-" <br/>

-   one <br/>
-   two <br/>
-   three <br/>

start with "+" <br/>

-   1111 <br/>
-   2222 <br/>
-   3333 <br/>

---


#### Ordered list {#ordered-list}

start with "." <br/>

1.  one <br/>
2.  two <br/>
3.  three <br/>

start with ")" <br/>

1.  1111 <br/>
2.  2222 <br/>
3.  3333 <br/>

---


#### Description list (Unordered list) {#description-list--unordered-list}

Elijah Wood
: He plays Frodo <br/>

Sean Astin
: He plays Sam, Frodo's friend <br/>

---


### Drawers {#drawers}

before the drawer <br/>

inside the drawer <br/>

after the drawer <br/>

---


### Block {#block}

org 中的block 即是 md中的shortcodes.[参考shortcode](#shortcode) <br/>

---


## Tables {#tables}

---


### Normale {#normale}

| key  | value | desc  |
|------|-------|-------|
| a    | 1     | a = 1 |
| b    | 2     |       |
| c    |       |       |
| d    |       |       |
| abdc |       |       |

---


### Column Width and Alignment {#column-width-and-alignment}

| 1 | one                 | some   |
|---|---------------------|--------|
| 2 | two                 | boring |
| 3 | this is a long text | column |

---


### Column Groups {#column-groups}

| N || N^2 | N^3 | N^4 || sqrt(n)   | sqrt[4](N) |
|---|-----|-----|-----|-----------|------------|
| 1 || 1   | 1   | 1   || 1         | 1          |
| 2 || 4   | 8   | 16  || 1.4142136 | 1.1892071  |
| 3 || 9   | 27  | 81  || 1.7320508 | 1.3160740  |

---


## Hyperlinks {#hyperlinks}

---


### Link Format {#link-format}

with description <br/>
[link with description](https://orgmode.org/manual/Link-Format.html) <br/>

without description <br/>
<https://orgmode.org/manual/Link-Format.html> <br/>

---


### Internal Links {#internal-links}

1.  "\\[\\[#FirstLink\\]\\]" [Entry with "CUSTOM_ID"](#FirstLink) <br/>
2.  "\\[\\[\*FirstLink\\]\\]" [FirstLink](#firstlink) <br/>
3.  "\\[\\[FirstLink\\]\\]"  <br/>
4.  "\\[\\[SecondLink\\]\\]"  <br/>

<!--listend-->

```text
[[#target]] 只会找 Entry with CUSTOM_ID为target
[[*target]] 只会找 Headline name为target
[[target]] 优先找 entry with <<target>>; 其次Name为target
```

---


#### Entry with "CUSTOM_ID" {#FirstLink}

---


#### FirstLink {#firstlink}

---


#### List has \\&lt;\\&lt;FirstLink\\&gt;\\&gt; {#list-has-firstlink}

1.  one <br/>
2.  <span class="org-target" id="org-target--FirstLink"></span>two <br/>

---


#### Table has Name \\&lt;\\&lt;FirstLink\\&gt;\\&gt; \\&lt;\\&lt;SecondLink\\&gt;\\&gt; {#table-has-name-firstlink-secondlink}

<a id="table--FirstLink"></a>

| a | b |
|---|---|
|   |   |

<a id="table--SecondLink"></a>

| b  | b |
|----|---|
| cc | c |

---


### External Links {#external-links}

---


#### file {#file}

1.  搜索文件 <br/>
    ```text
    [[file:10_ox_hugo.org]]
    ```
    [{{< relref "10_ox_hugo" >}}]({{< relref "10_ox_hugo" >}}) <br/>
    [带有注释的文件连接]({{< relref "10_ox_hugo" >}}) <br/>
2.  搜索文件中的Headline <br/>
    ```text
    [[file:10_ox_hugo.org::*ShortCode]]
    ```
    [{{< relref "10_ox_hugo#shortcode" >}}]({{< relref "10_ox_hugo#shortcode" >}}) <br/>
3.  搜索文件中的Headline <br/>
    ```text
    [[file:10_ox_hugo.org::ShortCode]]
    ```
    [{{< relref "10_ox_hugo#shortcode" >}}]({{< relref "10_ox_hugo#shortcode" >}}) <br/>

---


#### http, https {#http-https}

<https://orgmode.org> <br/>
<https://orgmode.org/> <br/>

---


#### id (link to org file by ID property) {#id--link-to-org-file-by-id-property}

search org file for Headline has ID property "ox-hugo" <br/>
[10_ox_hugo.md]({{< relref "10_ox_hugo.md#shortcode" >}}) <br/>

---


## \TODO Items {#todo-items}

---


### <span class="org-todo todo TODO">TODO</span> Headline has TODO {#headline-has-todo}

---


### <span class="org-todo todo TODO">TODO</span> TODO dependencies {#todo-dependencies}

---


#### <span class="org-todo done DONE">DONE</span> one {#one}

---


#### <span class="org-todo todo TODO">TODO</span> two {#two}

---


### Priorities {#priorities}

---


#### <span class="org-todo todo TODO">TODO</span> Write letter to Wen {#write-letter-to-wen}

---


#### <span class="org-todo todo TODO">TODO</span> Write letter to Mom {#write-letter-to-mom}

---


### Breaking Down Tasks into Subtasks {#breaking-down-tasks-into-subtasks}

---


#### <span class="org-todo todo TODO">TODO</span> Call people <code>[1/2]</code> {#call-people}

---

<!--list-separator-->

- <span class="org-todo todo TODO">TODO</span>  XiaoMing

    ---

<!--list-separator-->

- <span class="org-todo done DONE">DONE</span>  XiaoBai

    ---


### <span class="org-todo todo TODO">TODO</span> Checkboxes <code>[1/3]</code> {#checkboxes}

-   [-] call people <code>[1/3]</code> <br/>
    -   [ ] XiaoMing <br/>
    -   [X] XiaoBai <br/>
    -   [ ] Sam <br/>
-   [X] order food <br/>
-   [ ] think about what music to play <br/>

---


## Tags {#tags}

---


### With Tag "work" <span class="tag"><span class="work">work</span></span> {#with-tag-work}

---


### With Tag "home" <span class="tag"><span class="home">home</span></span> {#with-tag-home}

---


## Dates and Times {#dates-and-times}

---


### Timestamps {#timestamps}

1.  active timestamp <br/>
    <span class="timestamp-wrapper"><span class="timestamp">&lt;2025-09-10 Wed 10:00&gt;</span></span> <br/>
2.  inactive timestamp <br/>
    <span class="timestamp-wrapper"><span class="timestamp">[2025-09-10 Wed 10:00]</span></span> <br/>
3.  time range <br/>
    <span class="timestamp-wrapper"><span class="timestamp">[2025-09-10 Wed 10:00-12:00]</span></span> <br/>
4.  time/date range <br/>
    <span class="timestamp-wrapper"><span class="timestamp">[2025-09-10 Wed]&#x2013;[2025-09-13 Sat]</span></span> <br/>
    <span class="timestamp-wrapper"><span class="timestamp">[2025-09-10 Wed 10:00]&#x2013;[2025-09-13 Sat 09:00]</span></span> <br/>

---


### Deadlines and Scheduling {#deadlines-and-scheduling}

---


#### <span class="org-todo todo TODO">TODO</span> Deadlines {#deadlines}

---


#### <span class="org-todo todo TODO">TODO</span> Scheduling {#scheduling}

---


## Markup for Rich Contents {#markup-for-rich-contents}

---


### Paragraphs {#paragraphs}

<style>.org-center { margin-left: auto; margin-right: auto; text-align: center; }</style>

<div class="org-center">

this is center <br />
content <br/>

</div>

```text
* this is examples
** content
```

> this is quote <br/>

---


### Emphasis and Monospace {#emphasis-and-monospace}

| key | format                                   | format2                            |
|-----|------------------------------------------|------------------------------------|
|     | normal                                   | 普通                               |
| /\* | **bold**                                 | **粗体**                           |
| //  | _italics_                                | _斜体_                             |
| =   | `monospace`                              | `代码`                             |
| ~   | `key-binding`                            | `等宽`                             |
| +   | ~~strike-through~~                       | ~~删除线~~                         |
| /\_ | <span class="underline">underline</span> | <span class="underline">下划线</span> |

---


### Subscripts and Superscripts {#subscripts-and-superscripts}

subscripts: <br/>
10^8 <br/>

superscipts: <br/>
R<sub>sun</sub> <br/>

---


### Embedded LaTex {#embedded-latex}

---


### Literal Examples {#literal-examples}

```emacs-lisp { linenos=true, linenostart=1, hl_lines=["2"] }
(message "H1")
(message "H2")
(message "H3")
```

---


### Images {#images}

link to an image without description part <br/>
![](ox-hugo-export.png) <br/>

[link to an image with description](ox-hugo-export.png) <br/>

---


### Horizontal Rules {#horizontal-rules}

up aaaaaaaaaaaa <br/>

down bbbbbbbbbbb <br/>

---


### Creating Footnotes {#creating-footnotes}

一个脚注[^fn:1] <br/>

匿名脚注[^fn:2] <br/>

inline footnote[^fn:3] <br/>

---


## 引用块、代码块 与 Shortcode {#shortcode}

---


### 引用块 {#引用块}

1.  hint <br/>
    
    > [!NOTE] <br/>
    > this is hint: note <br/>
    
    <!--quoteend-->
    
    > [!TIP] <br/>
    > this is hint: tip <br/>
    
    <!--quoteend-->
    
    > [!IMPORTANT] <br/>
    > this is hint: important <br/>
    
    <!--quoteend-->
    
    > [!WARNING] <br/>
    > this is hint: warning <br/>
    
    <!--quoteend-->
    
    > [!CAUTION] <br/>
    > this is hint: caution <br/>

---


### Hugo Shortcode {#hugo-shortcode}

---


#### qr {#qr}

{{< qr >}}
<https://github.coma> <br/>
{{< /qr >}}

---


#### vimeo {#vimeo}

{{< vimeo 55073825 >}}

---


#### youtube {#youtube}

{{< youtube 0RKpf3rK57I >}}

---


### Hugo book Shortcode {#hugo-book-shortcode}

---


#### columns {#columns}

{{% columns %}}
-   a title <br/>
    aaaaaaaaaaaaa content <br/>
-   b title <br/>
    bbbbbbbbbbb content <br/>
-   c title <br/>
    cccccccccccccccccc content <br/>

this is columns <br/>

1.  abcoulomb <br/>
2.  sfsdf <br/>
3.  sadfdsf <br/>
{{% /columns %}}

---


#### details {#details}

{{% details title="this_is_details" %}}
this is details s dsfadsfs <br/>
{{% /details %}}

---


#### steps {#steps}

{{% steps %}}
this is step <br/>

1.  one step <br/>
2.  two step <br/>
3.  three step <br/>
{{% /steps %}}

---


#### tabs {#tabs}

{{< tabs >}}
{{< tab a title >}}
aaaaaaaa content <br/>
{{< /tab >}}

{{< tab b title >}}
bbbbb content <br/>
{{< /tab >}}

{{< tab c title >}}
c ccccccccccc sf <br/>
content <br/>
{{< /tab >}}
{{< /tabs >}}

[^fn:1]: A footnote is started by a footnote marker in square brackets in column 0, no indentation allowed. It ends at the next footnote definition, headline, or after two consecutive empty lines. <br/>
[^fn:2]: this is the inline definition of this footnote
[^fn:3]: a definition
