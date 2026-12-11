+++
title = "eshell"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

emacs自带的shell解释器, 正在尝试使用, 期望可以取代其他shell解析器(比如bash, zsh) <br/>
[官方文档](https://linuxtoy.org/archives/emacs-eshell.html) <br/>

优势: <br/>

1.  emacs自带, 不同os环境统一 <br/>
2.  语法支持tramp <br/>
    
    ```text
    cd /method:user@host#22:/path
    ```


## eshell &amp;&amp; elisp {#eshell-and-and-elisp}

1.  defun为 eshell/xxx的函数, 可以在eshell中直接调用xxx <br/>

---


## eshell script {#eshell-script}

官方不建议在eshell中写shell脚本, eshell脚本也是以.sh结尾 <br/>

---


### 变量赋值 {#变量赋值}

eshell 脚本中使用elisp语法给变量赋值 <br/>

```text
(setq remote_temp "/ssh:clay@192.168.0.97:~/temp")
```

---


### 变量使用 $ {#变量使用}

基本与shell相同, 具体可以详见官方说明 <br/>

```text
eshell/rm -r $remote_temp
```

