+++
title = "Emacs lisp"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 2
bookCollapseSection = false
+++

## 基础语法 {#基础语法}

---


### 函数重载 {#函数重载}

elisp没有重载的概念, 直接覆盖原定义即可. 相关函数: <br/>

1.  advice-add <br/>
    根据key来决定old_fun 与 new_fun的关系 <br/>
    
    | key           | desc                          |
    |---------------|-------------------------------|
    | filter-return | 先执行old. new对old的结果再处理 |
    | before        | 先执行new, 过滤一下数据, 再把结果给old |
    | around        | 先执行new, 并在new中主动调用old(也可以不调用) |
2.  使用defune 覆盖原函数定义 <br/>
    如果只是重载, 应该使用这种方法. advice-add的本意不是用来override <br/>

---


## elisp &amp;&amp; shell {#elisp-and-and-shell}

---


### bash调用elisp {#bash调用elisp}

1.  elisp代码写入el文件(eshell script) <br/>
2.  bash调用emacs执行el文件 <br/>
    ```text
    # 实际还是emacs 执行的elisp代码
    emacs -u clay --script /Users/clay/.emacs.d/lisp/fun/init-hexo-fun.el
    ```

---


### elisp 调用bashe {#elisp-调用bashe}

```text
(setq my-command
(concat "IFS=: read -ra dirs <<<\"$PATH\"\n"
        "for dir in ${dirs[@]}; do\n"
        " echo got dir \"$dir\"\n"
        "done\n"))
(shell-command (format "bash -c %s" (shell-quote-argument my-command)))
```

---


## 参考文档 {#参考文档}

1.  [水木社区Emacs版](http://smacs.github.io/elisp/02-elisp-basic.html) <br/>
2.  [lisp的本质](https://www.csdn.net/article/2012-11-22/2812113-The-Nature-Of-Lisp) <br/>

