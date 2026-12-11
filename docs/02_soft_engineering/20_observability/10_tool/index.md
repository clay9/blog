+++
title = "Grafana, loki, alloy"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 10
bookCollapseSection = false
+++

<div class="hint">

当前状态: 正在使用Logs (grafana, loki, alloy) <br/>
下个状态: 使用metrics, traces <br/>

</div>


## 总览 {#总览}

alloy 负责收集, loki 负责存储日志, grafana 负责展示 <br/>

---


## Alloy {#alloy}

需要关注配置: <br/>

1.  日志json 解析 <br/>
2.  loki label 的设置 <br/>

---


## Loki {#loki}

不需要特殊配置; <br/>
了解Loki 是通过label 建立日志索引. <br/>
好处是, 日志存储变小; 坏处是, 日志搜索要通过label <br/>

---


## Grafana {#grafana}

了解: <br/>

1.  配置文件可通过 provisioning 自定义, 方便统一管理配置 <br/>
2.  配置主要分为datasource, dashboard, alerting <br/>
3.  grafana 的dashboard 可定制性很高 <br/>

