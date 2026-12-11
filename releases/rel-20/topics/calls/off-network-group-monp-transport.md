# 离网组呼的 MONP 消息发到哪里？接收端怎样识别？

发送时，MCPTT 客户端把**一整条 MONP 消息**放进 UDP 报文，占满其载荷。目的地址是该 MCPTT 组的组播 IP 地址，目的端口是 **8809**，发送时把 IP TTL 设为 **255**。

接收时看两项：报文是否到了**本组的组播地址**，UDP 端口是否为 **8809**。两项都满足，客户端须把它当作收到的 MONP 消息。255 是发送方设置的 TTL；本条没有要求接收方用 TTL 等于 255 作为识别条件。

8809 是这里的 MONP 端口；要找离网组呼的语音端口或话权控制端口，应看[会话描述中的两条媒体行](off-network-group-session-description.md)。想先了解媒体与信令在架构图里怎么区分，可读[离网双终端功能模型](read-the-off-network-two-ue-functional-model.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.2.1.1.1 发送项 1、接收项 2 及末段。
