+++
title = "案例1: 依赖引用"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

## 案例背景 {#案例背景}

有三个Service: GateService, ActorService, RoomService. <br/>
三个Service 需要的路由信息: <br/>

-   GateService <br/>
    player.actor_service_id, player.room_service_id <br/>
-   ActorService <br/>
    player.gate_service_id, player.room_service_id <br/>
-   RoomService <br/>
    player.gate_service_id, player.actor_service_id <br/>

其中GateService 产生事件: <br/>

1.  UserSessionConnected <br/>
2.  UserSessionClosed <br/>

GateService -&gt; ActorService : 更新player.gate_service_id <br/>

RoomService 产生事件: <br/>

1.  UserEnteredRoom <br/>
2.  UserLeftRoom <br/>

RoomService -&gt; ActorService: 更新player.room_service_id <br/>

ActorService 负责更新 <br/>
GateService 中的player.room_service_id <br/>
RoomService 中的player.gate_service_id <br/>

---


## 问题描述 {#问题描述}

从单个Service 角度来看, 还好: <br/>

-   GateService : 我产生Session 事件; 需要维护player.room_service_id <br/>
-   RoomService : 我产生Room 事件; 需要维护player.gate_service_id <br/>
-   ActorService: 玩家权威数据, 所有事件都告诉我, 我来负责处理玩家状态; 并更新其他Service 状态 <br/>

但是混在一起看, 就完蛋了, 互相引用, 导致非常的负责. <br/>

解决方案 <br/>

1.  尝试过订阅发布模式, 不是很好用. (RPC 消息本身是命令Command 语义, 而发布订阅需要Event 事件语义) <br/>

