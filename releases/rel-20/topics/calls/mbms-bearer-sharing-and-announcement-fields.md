# MBMS 承载能给哪些组共用？公告通常有三个必填项，什么时候只剩 TMGI？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.7.1、10.7.2.1：MC 业务共用的 MBMS（多媒体广播多播业务）传输规则，以及 MC 业务服务器发给 MC 业务客户端的承载公告。TMGI 指临时移动组标识。

## 承载不专属于某个业务或某次组通信

判断共享同一 MBMS 承载是否在本节适用范围内。

任一 MC 业务都可以为任一 MC 业务组使用 MBMS 承载。同一承载可服务一个组内的一项或多项 MC 业务，也可同时服务多个组通信。这是允许的用法，不是每组都要开通 MBMS。各业务执行相关流程的前提、功能实体执行后的行为，分别由 MCPTT 的 TS 23.379、MCVideo 的 TS 23.281 和 MCData 的 TS 23.282 规定。（§10.7.1；总则第 1 段（承载可供哪些业务和组通信使用）、业务规范清单及其后正文）

## 通常公告要回答三个问题：哪条承载，哪个区域，媒体和话权怎么描述

MC 业务服务器向 MC 业务客户端发公告，且公告本身不是在 MBMS 承载上发送。

表中三个 M（必填）字段是 TMGI、适用广播区域的服务区标识列表，以及 SDP 信息。SDP 描述可使用此承载的组适用的媒体和话权控制信息；编解码器、协议标识和前向纠错（FEC）是示例，不是三个分别标为必填的字段。（§10.7.2.1；信息流方向、表 10.7.2.1-1：TMGI、List of service area identifier、SDP information 及表注）

## 例外看公告走哪条路，而不是看它公告的是什么

公告本身在一条 MBMS 承载上发送。

按表注，只有 TMGI 仍然必填，其余所有列出的属性都可选。这包括通常标为 M 的服务区标识列表和 SDP；它们可以出现，但不是必须出现。（§10.7.2.1；表 10.7.2.1-1 末行 NOTE；与表内三个 M 对读）

## 漫游、中继和多载波各有一个可选字段

读取公告中的 Alternative TMGI、QCI 和 Frequency；三项均为 O（可选）。

Alternative TMGI 是可供漫游场景使用的备选 TMGI 列表。ProSe UE 到网络中继可利用公告中的 QCI，确定经 PC5 转发给远端 UE 的多播分组所用的逐分组优先级。支持多载波时，Frequency 用于标明频率。用途说明没有把这些字段改成必填。（§10.7.2.1；表 10.7.2.1-1：Alternative TMGI、QCI、Frequency）

## 控制是否监测、是否要求确认，与已经收到回报是两回事

读取公告中的 Monitoring state、Announcement acknowledgment 和 ROHC information；三项均为 O。

Monitoring state 控制客户端是否主动监测 MBMS 承载质量，不是测量结果。Announcement acknowledgment 表明服务器是否要求客户端确认这份公告，本字段不是客户端的回执。ROHC 信息指示头压缩的使用情况，并提供要通知 ROHC 解码器的信道参数。（§10.7.2.1；表 10.7.2.1-1：Monitoring state、Announcement acknowledgment、ROHC information）

## 适用边界

公告描述可用承载，不是客户端的收听报告或回执，也不证明媒体已在此承载上传输。业务专用前提与结果另见各自规范；本信息流不规定具体协议编码。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [理解 QCI 的使用者：在网架构中的远端 UE 与 ProSe 中继角色](../identity/on-network-ue-relay-roles.md)
- [另查 MCPTT 在网多播定时器：不是公告字段规则](../identity/mcptt-on-network-mbms-mbs-timers.md)
- [MBMS 承载发现与媒体分发：查承载时给什么，选中承载后再谈什么？](mbms-discovery-and-media-distribution-fields.md)
- [MBMS 监听状态怎么报？服务器如何指定谁要上报 MBMS 暂停？](mbms-listening-status-and-suspension-reporting.md)
