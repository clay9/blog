+++
title = "tramp"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 3
bookCollapseSection = false
+++

全称 transparent remote access multiple protocol <br/>
tramp是用来编辑远端文件的模块, 支持多种协议 ssh, ftp, smb, adb等, 常用method <br/>

-   ssh <br/>
-   su | sudo <br/>
    ```text
    # 这种并不连接到远程主机, 而是允许使用另一个用户身份打开本地文件
    /su:root:path/
    ```


## 用法 {#用法}

---


### basic {#basic}

```text
/method:user@host#port:/path/to/file

# example 1
/ssh:clay@192.1.1.1#22:~

# example 2 windows下可以使用putty作为ssh的client
/plink:clay@192.1.1.1:~
```

---


### set default method {#set-default-method}

```text
(setq tramp-default-method "plink")

; 设置之后的例子
; 可以设置linux和windows下默认的method，之后就无需考虑操作系统
/-:clay@192.1.1.1:~
```

---


### multiple hop {#multiple-hop}

```text
# 在本机上,    通过clay用户登录到host1
# 再在host1上, 通过admin登录到host2
/ssh:clay@host1|ssh:admin@host2:/path
```

---


### su | sudo {#su-sudo}

```text
# 使用sudo打开远程文件
/-:clay@192.1.1.1|sudo::/path

# 使用sudo打开本地文件
# su::默认的是 su:root@localhost. 配置在tramp-default-method-alist
/su::local-path
/su:user@localhost:/local-path
/sudo:root@localhost:/local-path
```

---


### use with bookmarks {#use-with-bookmarks}

tramp使用的时候 需要使用到method user host path的组合，一般较长 <br/>

我们更希望使用较短的shortcut去远程打开某个file <br/>

这里推荐的方法是bookmark. 理由: <br/>

1.  bookmark emacs内置, 而且非常方便 <br/>
2.  bookmark 的配置信息 可以方便git管理 <br/>

使用方法: <br/>

```text
# 1.远程连接
C-x f /ssh:clay@192.1.1.1:~

# 2.添加到bookmark
C-x C-f BOOK-NAME RET

# 3.查看bookmark
C-x C-f

# 4.管理bookmark配置文件
~/.emacs.d/bookmarks

# 5.管理auth信息文件
~/.emacs.d/authinfo
```

