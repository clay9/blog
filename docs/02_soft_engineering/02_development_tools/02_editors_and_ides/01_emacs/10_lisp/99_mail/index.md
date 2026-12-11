+++
title = "mail"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 99
bookCollapseSection = false
+++

不建议使用, 没啥意义 <br/>


## 简述 {#简述}

emacs 流行的email client 有mu4e, notmuch, gnus等 <br/>
因为对email不是刚需, 只是轻度使用, 所以这里选了内置对gnus. 理由如下: <br/>

1.  emacs 内置 <br/>
2.  顺便尝试 newsgroup <br/>
3.  轻度使用email <br/>
    
    ```text
    反而发现gnus非常难配置, 因为可定制的选项太多了, 所以不是很友好
    ```

gnus的缺点: <br/>

1.  配置复杂, 花了24h才看完官方文档. 发现实际用到的也就5% ? <br/>
2.  gnus是单线程, 所以如果网络不好, 非常容易把emacs卡住, 比如访问gmail <br/>

---


## 基本概念 {#基本概念}

gnus概念划分比较友好, server, group, summary, article <br/>
各司其职, 又互相联系, 比较方便, 具体可以参考官方文档 <br/>

---


## 操作流程 {#操作流程}

1.  设置server <br/>
2.  subscribe group <br/>
3.  enter group. show summary <br/>
4.  read article <br/>

---


## group level {#group-level}

group在gnus中是比较重要的概念. 而group level 可以更好的理解group <br/>

官方描述中: <br/>
subscribe  : 1 - guns-level-subscribed (5) <br/>
unsubscribe: gnus-level-unsubscribed (7) <br/>
zommbie: 8 <br/>
killed: 9 <br/>

```text
level越高越不重要
```

可以发现killed group有最高的level, 而unsubscribe level 和 subscribe level实际在gnus中处理差异不大. <br/>
所以如果不想看到某个组, 直接kill. <br/>
因为Gnus 不会向server询问zoomibe &amp;&amp; killed group的数据 <br/>

gnus-group-list-group 显示 unread subscribe <br/>
gnus-group-list-all-group 显示 subscribe &amp;&amp; unsubscribe <br/>

---


## mail {#mail}

mail 在gnus中是一种特殊的group. 特殊在哪...TODO 待补充 <br/>
mail的设置非常简单, 因为我的需求只是阅读邮件, 所以使用了nnimap作为backend. <br/>
实际上gnus支持的mail back非常的多, 功能也非常强大 <br/>

---


### gmail 或者 国外的mail {#gmail-或者-国外的mail}

不建议使用国外mail, 网络不好会卡住emacs <br/>
如果一定要用, 推荐使用代理. 代理可以在emacs中配置, 也可以在代理软件中配置. <br/>
比如gmail: <br/>
imap.gmail.com:993 <br/>
smtp.gmail.com:587 <br/>

```text
下面的为个人猜测, 未验证
```

如果设置了代理, 还是无法连接, 有可能是短时间连接次数过多, 被gamil服务器暂时拦截了 <br/>
等一段时间再试即可 <br/>

