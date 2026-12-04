# MBMS 监听状态怎么报？服务器如何指定谁要上报 MBMS 暂停？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.7.2.2–10.7.2.3。监听状态报告从 MC 业务客户端发往服务器；暂停上报指令从服务器发往客户端。M 表示必填，O 表示可选。

## 监听状态按 TMGI 上报，标明是哪名用户

MC 业务客户端向 MC 业务服务器报告 MBMS 监听状态。

报告必须带上报用户的 MC 业务 ID、一个或多个 TMGI，以及每个 TMGI 对应的 MBMS 监听状态。用户 ID 标识上报人；监听状态按 TMGI 区分。（§10.7.2.2；信息流方向、表 10.7.2.2-1：MC service ID、TMGI(s)、MBMS listening status(s)（均为 M））

## 监听状态必填；每个 TMGI 的接收质量等级可选

服务器判断是否从 MBMS 承载切到单播承载，或从单播切到 MBMS。

监听状态报告是这项判断的输入。客户端可以附上按 TMGI 区分的接收质量等级；这些等级有助于保持业务连续，可能帮助选择另一承载。具体怎样使用质量等级由实现决定；没有质量等级并不意味着没有监听状态，收到报告也不等于已经切换。（§10.7.2.2；正文：MBMS 与单播两个切换方向、表 10.7.2.2-1：MBMS reception quality level(s)（O）及表注）

## 单播：给特定客户端打开或关闭暂停上报

MC 业务服务器通过单播承载向 MC 业务客户端发送 MBMS 暂停上报指令。

指令两项必填：MC 业务 ID 和 Suspension reporting。后者控制这个特定客户端是否上报 MBMS 暂停。（§10.7.2.3；单播信息流方向、表 10.7.2.3-1：MC service ID、Suspension reporting（均为 M））

## 组播：指明必须上报暂停的客户端子集

MC 业务服务器通过组播承载向 MC 业务客户端发送 MBMS 暂停上报指令。

表中只有一个必填项：Suspension reporting client subset。它给出一个可以唯一确定的客户端子集，子集内的客户端必须上报 MBMS 暂停。仅凭收到组播不能认定自己就是指定的上报者；组播表也没有单播表的两个字段。（§10.7.2.3；组播信息流方向、表 10.7.2.3-2：Suspension reporting client subset（M），shall report）

## 适用边界

监听状态报告为承载选择提供信息，不是切换命令。暂停上报指令管的是谁要报告 MBMS 暂停，不是要求客户端暂停承载，也不是客户端回报的暂停状态。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [在网架构：区分 MC 应用功能、SIP 核心和 EPS 承载](../identity/on-network-application-sip-and-bearer-layers.md)
- [另一个问题：MCPTT 的 MBMS/MBS 子信道释放与重发参数，不是监听报告字段](../identity/mcptt-on-network-mbms-mbs-timers.md)
- [MBMS 承载能给哪些组共用？公告通常有三个必填项，什么时候只剩 TMGI？](mbms-bearer-sharing-and-announcement-fields.md)
- [MBMS 承载发现与媒体分发：查承载时给什么，选中承载后再谈什么？](mbms-discovery-and-media-distribution-fields.md)
