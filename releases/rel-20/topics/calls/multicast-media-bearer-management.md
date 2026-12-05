# 组播媒体承载由谁激活、修改或停用？激活时怎样指定广播区域？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§10.11.4，适用于在网 MC 业务的组播媒体承载。这里说的是 MBMS 承载管理，不是给每个终端单独申请资源。

## 三种操作由同一个逻辑角色执行，各用对应的 MBMS 过程

MC 业务服务器要激活、修改或停用组播媒体承载。

三种操作中，MC 业务服务器都承担 GCS AS 功能，并且必须使用 TS 23.468 为该操作规定的过程：激活用 Activate MBMS Bearer，修改用 Modify MBMS Bearer，停用用 Deactivate MBMS Bearer。这里说的是服务器承担的功能，不是要求另外部署一台 GCS AS。（§10.11.4；激活段第一句、停用段、修改段）

## 终端预计会在哪个广播区域，也要计入激活范围

MC 业务服务器确定在哪些广播区域激活承载。

服务器必须在有支持 eMBMS 的 UE、或预计有这类 UE 的广播区域激活 MBMS 承载。不要求等到终端已经出现在区域内；这里的条件指支持 eMBMS 的终端，而不是任意终端。（§10.11.4；激活段第二句）

## 广播区域参数可以用服务区标识、小区标识，或两者一起构造

服务器执行 Activate MBMS Bearer 过程，需要构造其中的 MBMS 广播区域参数。

服务器必须使用 MBMS 服务区标识（MBMS SAI）、小区标识（cell ID），或同时使用两类标识来构造区域参数。原文是“和/或”，不是每次都要同时给两类；这条参数要求写在激活过程，不把它当作停用、修改的通用必填项。（§10.11.4；激活段第三句）

## 适用边界

本节指向 TS 23.468 的具名过程，不展开消息编码、预计位置的判断方法或承载就绪的判据，也没有规定 5GS MBS 的对应流程。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [另查激活后承载就绪如何通知，不把发起激活当成已经可用](mbms-bearer-event-notification-readiness-and-unicast-decision.md)
- [对照单播承载：走会话更新的修改流程，不是 Modify MBMS Bearer](unicast-resource-modification.md)
- [同一通信会话里，为什么一通组呼结束后还保留传输控制资源？](separate-transmission-control-and-media-resources.md)
- [多通组呼共用 EPS 承载时，承载优先级按哪一通算？](shared-eps-bearer-priority.md)
