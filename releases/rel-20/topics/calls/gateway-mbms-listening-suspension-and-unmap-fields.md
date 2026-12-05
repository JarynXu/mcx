# 网关如何告诉客户端 MBMS 承载的监听或暂停状态？解除组映射时传什么？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§11.5.3.2.5–11.5.3.2.8。这里看 MC 网关终端（MC gateway UE）与非 3GPP 设备上的 MC 客户端之间的一段。监听和暂停都按承载标识 TMGI 报告；解除映射另有一问一答。

## 监听报告：每个 TMGI 都有监听状态，质量等级可不报

网关向设备上的客户端发送 §11.5.3.2.5 的监听状态报告时。

必填 TMGI(s) 和每个 TMGI 对应的 MBMS 监听状态；接收质量等级可选，若提供，也按 TMGI 给出。这张表只有这三项，没有非 3GPP 传输资源建立参数。（§11.5.3.2.5；§11.5.3.2.5 引言的方向；表 11.5.3.2.5-1 的三行：TMGI(s) 和 MBMS listening status(s) 均为 M，MBMS reception quality level(s) 为 O）

## 暂停指示：报告的是承载的暂停状态，不是组映射的处理结果

网关向设备上的客户端发送 MBMS 承载暂停指示时。

表中只有两项，均必填：TMGI(s) 和每个 TMGI 的 MBMS 暂停状态。没有接收质量等级，也没有组 ID；不能把这条指示当成解除了某个组的映射。（§11.5.3.2.6；§11.5.3.2.6 引言；表 11.5.3.2.6-1：TMGI(s)、MBMS suspension status(s) 及其 per TMGI 描述）

## 解除映射请求：客户端把服务器给的解除映射信息交给网关

设备上的客户端从 MC 业务服务器收到 UnMapGroupToBearer 消息，再把其中的详情发给网关。

四项都必填：MC 业务用户的 MC service ID、相关组呼的 MC service group ID、不再用于该组呼的 SDP 媒体流标识，以及标识 MBMS 承载的 TMGI。组 ID 行原文写 MBS session，媒体流行写 MBMS session；保留这个用词差异，不由此推断是两个会话或两套流程。（§11.5.3.2.7；§11.5.3.2.7 引言的消息来源与信息流方向；表 11.5.3.2.7-1 的四个 M 行，尤其是组 ID、媒体流标识和 TMGI 的描述）

## 解除映射应答：只给解除映射的成功或失败

网关向设备上的客户端返回 UnMapGroupToBearer 应答时。

表中唯一字段是必填的 UnMapGroupToBearer Status，表示成功或失败。应答表没有再列请求中的用户、组、媒体流或 TMGI；这个结果不是整个 MBMS 承载已释放、也不是整场组呼已结束的确认。（§11.5.3.2.8；§11.5.3.2.8 引言；表 11.5.3.2.8-1 唯一数据行的 M 和 Success or failure response）

## 适用边界

两处条款都叫 MC GW MBMS listening status report。本页取第二处（§11.5.3.2.5），不把另一张同名表的字段并入。M 表示必填，O 表示可选。以下是逻辑信息流，不是报文编码或暂停、解除映射的触发条件。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [若报告的接收方是 MC 业务服务器而不是设备客户端，改看客户端与服务器之间的监听状态和暂停上报](mbms-listening-status-and-suspension-reporting.md)
- [区分设备客户端与网关之间的本地信令，以及网关转发的参考点](../identity/gateway-ue-relayed-reference-points-and-gw-local.md)
- [查看解除映射和停止转发的流程](gateway-mbms-announcement-group-mapping-and-unmapping.md)
- [查看承载暂停时双方怎样转报](gateway-mbms-suspension-indication-and-listening-status.md)
