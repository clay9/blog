+++
title = "GNU Global"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

在project中生成TAGS文件, 方便索引 <br/>

```text
建议使用lsp代替, global响应虽然快速, 但是不如lsp实时定位方便
```


## 安装 {#安装}

```text
sudo apt install global
```

---


## 使用 {#使用}

```text
# step1 make tag-files (GPATH, GRTAGS, GTAGS)
gtags

# *step2 maybe make htlm
htags

# step3 find
global X    #find tag
global -r X #find rtag
global -s X #find symbol
```

---


### GPATH, GRTAGS, GTAGS {#gpath-grtags-gtags}

GTAGS 中包含了定义 <br/>
GRTAGS中包含了引用 <br/>
GPATH 中是路径名字 <br/>

对于C++来说 <br/>
tag包含了class, struct, global-function &amp;&amp; class-function <br/>
但是不包含class-symbol(成员变量), 局部变量, 全局变量 <br/>
rtags中包含了tag中内容的引用 和 非tag中内容的引用(比如成员变量) <br/>

所以使用global来查找的时候, 参数非常有必要. 比如 <br/>
global X    是在GTAGS中查找, 所以是查找不到成员变量的, 因为成员变量没有在GTAGS中 <br/>
global -r X 是在GRTAGS中查找GTAGS中定义的内容的引用, 所以也是查找不到成员变量的 <br/>
global -s X 与-r相反, 是在GRTAGS中查找没有在GTAGS中定义内容的引用, 所以可以查找成员变量, 局部变量, 全局变量等 <br/>

---


### 对于C++的.h文件 {#对于c-plus-plus-的-dot-h文件}

通过gtags --config可以查看gtags生成tags-file的配置 <br/>

```text
wangruoxudeMacBook-Pro:~ clay$ gtags --config
:skip=HTML/,HTML.pub/,tags,TAGS,ID,y.tab.c,y.tab.h,gtags.files,cscope.files,cscope.out,cscope.po.out,cscope.in.out,SCCS/,RCS/,CVS/,CVSROOT/,{arch}/,autom4te.cache/,*.orig,*.rej,*.bak,*~,#*#,*.swp,*.tmp,*_flymake.*,*_flymake,*.o,*.a,*.so,*.lo,*.zip,*.gz,*.bz2,*.xz,*.lzh,*.Z,*.tgz,*.min.js,*min.css:langmap=c\:.c.h,yacc\:.y,asm\:.s.S,java\:.java,cpp\:.c++.cc.hh.cpp.cxx.hxx.hpp.C.H,php\:.php.php3.phtml
```

很明显上面会把.h当作c来处理, 而非C++, 因此我们需要修改其默认行为 <br/>

```text
# GTAGSFORCECPP 设置为非nil, 表示把.h当作C++来处理
export GTAGSFORCECPP=1
```

---


## 参考资料 {#参考资料}

[官方文档](https://www.gnu.org/software/global/manual/global.html) <br/>

