+++
title = "I/O 多路复用"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 11
bookCollapseSection = false
+++

I/O 多路复用允许一个线程同时监听多个fd, 当某个fd 就绪时, 通知线程进行相应的I/O 操作. <br/>


## I/O 多路复用机制 {#i-o-多路复用机制}

根据演进顺序为: <br/>

-   select <br/>
-   poll <br/>
-   epoll <br/>

select, poll 是过时的方案, 现在的主流方案是epoll <br/>

---


## epoll {#epoll}

---


### 水平触发LT, 边缘触发ET {#水平触发lt-边缘触发et}

-   水平触发: 只要FD 仍然处于可读状态, 就会持续通知 <br/>
-   边缘触发: 只有FD 状态发生变化时才通知 <br/>

<div class="hint">

实际项目中, LT, ET 有各自的应用场景: <br/>

LT: 稳健与开发效率. "简单正确优先" <br/>
ET: 性能更好. 减少无效唤醒. 但ET 模式下, 强制要求非阻塞I/O 且每次必须读到EAGAIN <br/>

</div>

