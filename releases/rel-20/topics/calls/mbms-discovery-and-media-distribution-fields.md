# MBMS 承载发现与媒体分发：查承载时给什么，选中承载后再谈什么？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.7.2.4–10.7.2.7：两组信息流都在 MC 业务服务器之间传递，一端承担 MBMS 承载控制角色。发现阶段按广播区和带宽查找；媒体分发阶段指明具体承载的 TMGI。

## 发现请求按区域和带宽查，不需要先知道 TMGI

MC 业务服务器向另一个承担 MBMS 承载控制角色的 MC 业务服务器请求发现承载。

请求必填适用 MBMS 广播区的服务区域标识列表、所需最大带宽；可填写期望的 QCI（服务质量类别标识）。发现请求的表里不列 TMGI。（§10.7.2.4；信息流方向；表 10.7.2.4-1：区域列表、Bandwidth（M），QCI（O））

## 发现响应把 TMGI 和请求成功的区域对应起来

承担承载控制角色的 MC 业务服务器向发起方答复发现请求。

必填两项：TMGI 列表及相关信息，以及与所列 TMGI 对应、此次请求成功的 MBMS 广播区的服务区域标识列表。支持多载波时可附上频率标识。QCI 也可选，供 ProSe 终端到网络中继确定经 PC5 向远端终端转发组播分组时采用的逐包优先级。（§10.7.2.5；信息流方向；表 10.7.2.5-1：TMGIs、区域列表（M），Frequency、QCI（O））

## 分发请求点名承载，并说明话权控制是否需要另用承载

MC 业务服务器向拥有所需承载、承担 MBMS 承载控制角色的 MC 业务服务器请求媒体分发。

必填四项：承载的 TMGI、所需最大带宽、话权控制是否需要独立承载，以及可使用此承载的组所适用的媒体与话权控制 SDP 信息（如编解码器、协议标识）。必填的是“是否需要”的答案，不是必须另建承载。期望 QCI 可选；针对特定组呼时可填写 MC 组 ID，表中仍标为可选。（§10.7.2.6；信息流方向；表 10.7.2.6-1：TMGI、Bandwidth、Separate floor control、SDP information（M），QCI、MC Group ID（O））

## 分发响应里的 QCI 是实际值，发送指示不等于媒体已发

拥有所需承载的承载控制方就媒体分发请求答复发起方。

必填 TMGI、所需最大带宽，以及可使用此承载的组所适用的媒体与话权控制 SDP 信息。另有三项可选：实际 QCI、标识组呼所用 SDP 媒体流的标识（如 MBMS 子信道），以及告诉业务服务器当前组通信的媒体是否应发送的指示。最后一项说的是应不应该发，不是送达回执。（§10.7.2.7；信息流方向；表 10.7.2.7-1：TMGI、Bandwidth、SDP information（M），QCI、Media stream identifier、Media distribution indicator（O））

## 适用边界

四张表描述服务器之间交换的信息，不是终端的接收报告。发现成功的区域不等于所有请求区域；分发响应也不证明媒体已经发送。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [后续配置问题：MCPTT 的 MBMS 子信道释放与映射重发计时（Stage 3）](../identity/mcptt-on-network-mbms-mbs-timers.md)
- [MBMS 承载能给哪些组共用？公告通常有三个必填项，什么时候只剩 TMGI？](mbms-bearer-sharing-and-announcement-fields.md)
- [MBMS 监听状态怎么报？服务器如何指定谁要上报 MBMS 暂停？](mbms-listening-status-and-suspension-reporting.md)
