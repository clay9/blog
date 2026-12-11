+++
title = "案例"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 20
bookCollapseSection = false
+++

## 案例描述 {#案例描述}

正常的请求逻辑是: <br/>

1.  client 向 ActorService 发起创建房间请求 <br/>
2.  ActorService 判断后给 RoomManagerService <br/>
3.  RoomManagerService 判断后给 RoomService <br/>
4.  RoomService 判断后回复 RoomManagerService <br/>
5.  RoomManagerService 回复ActorService <br/>
6.  ActorService 通知GateService <br/>
7.  GateService 回复ActorService <br/>
8.  ActorService 回复client 成功 <br/>

正常来说, Client 收到成功时, GateService 中已经存有了Client 的信息 <br/>
但是问题却是, Client 收到成功了, GateService 却没有Client 信息, 导致路由失败 <br/>

---


## 当时排查方案 {#当时排查方案}

背景: <br/>

1.  传统的监控系统, 只能通过每个Service 的日志来进行定位 <br/>
2.  系统刚刚进行了重构, 还未覆盖单元测试, 每个环节都不可靠 <br/>

经过了几个小时的时间, 才发现问题是: <br/>
新增了一个字段, 而RoomService 中没有更新, 导致赋值为空. <br/>
这个空字段, 从RoomService 一直传递给GateService. <br/>
而GateService 的接口定义中, 空字段也是符合的, 没有错误打印 <br/>

---


## 案例总结 {#案例总结}

暴露的问题: <br/>

1.  接口设计不合理 <br/>
    GateService 中同一个字段同时承担了两种不同的业务语义 <br/>
    导致GateService 对输入的合法性校验不足 <br/>
2.  Service 输入输出合法性校验 <br/>
    这个问题还需要再思考: <br/>
    1.  Service 对于纯转发的内容, 或不在自己业务范围内字段 要不要进入输入检测 <br/>
    2.  Service 有必要对每个输出进行合法性校验吗? 如果不校验输出只校验输入, 又会有什么不同 <br/>
3.  日志系统能力不足 <br/>
    对跨Service 的长链, 错误追踪能力非常差 <br/>
4.  测试的重要性 <br/>
    缺少单元测试, 导致每个环节看来都是不可靠的. 需要从收到Client 输入起, 排查每一个环节 <br/>
    如果有单元测试, 可以跳过很多环节 <br/>

虽然暴露了不少设计的缺陷 和 测试的遗漏, 但更严重的是问题排错. <br/>
整个排错过程中, 深刻感受到系统内部就像黑盒一样, 完全不透明, 只能通过日志努力还原 <br/>

期待的应该是有明确的调用链路, 在链路每个环节上有明确的上下文信息. <br/>
也许Traces 就是用来解决这个的? <br/>

<div class="hint">

TODO 补充: 使用Traces 几个月后, 补充该案例在Traces 下的排查过程 <br/>

</div>

<div class="hint">

暴露的另一个严重的问题是: 业务流程缺乏整体性. <br/>
每个Service 只完成了各自的部分, 没有人保证整个业务流程的正确性 <br/>

这部分内容不在可观测性中展开, 放在qygame <br/>
TODO 补充文档链接 <br/>

</div>

