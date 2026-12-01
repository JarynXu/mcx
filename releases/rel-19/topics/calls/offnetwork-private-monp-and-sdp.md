# 离网 MCPTT 私呼：MONP 发往哪里，SDP 要写什么？

**先分承载和内容。** MONP 是私呼控制消息，用 UDP 发送。私呼的 SDP 描述语音和话权控制，各自有媒体段和端口。MONP 的 UDP 目的端口不能决定 SDP 的语音或话权端口。

适用范围：Rel‑19 Stage 3，TS 24.379 V19.4.0 [§11.2.1.1.1–.2，印刷页 513](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=514)。这里是离网私呼共用规则，不是发起、应答或释放流程。

## MONP：发送口确定，接收口不能由本条定案

MCPTT 客户端把 MONP 消息作为 UDP 消息发往 MCPTT 用户的本地 IP 地址，**UDP 目的端口 `8809`，IP TTL `255`**。本条没有定义如何从用户 ID 得到该地址。

同一条的接收句要求将从 **`port TBD`** 收到的 UDP 消息按收到的 **`8809 messages`** 处理。不能用前面的发送值、离网组呼或 MCVideo 来补写这条接收规则。附注说，支持 IPv6 的客户端监听 IPv6 地址；这不要求客户端具备 IPv6 支持，也不补足接收端口。

## SDP：会话层用客户端单播 IP，下面分语音和话权

本条规定离网 MCPTT 会话只用 MCPTT 语音作为媒体，并包含一个媒体话权控制实体。私呼 SDP 按 RFC 4566 和 RFC 3264 生成。

| SDP 位置 | 本条要求 |
| --- | --- |
| 会话层 | `o=` 的用户名字段填 `-`；`s=` 的会话名填 `-`；`c=` 的网络类型填 `IN`，地址类型按本 MCPTT 客户端单播 IP 的版本填写，连接地址填该单播 IP。 |
| 语音媒体段 | `m=` 的媒体类型为 `audio`，协议为 `RTP/AVP`，格式列出 RTP 载荷类型编号；`i=speech`。用 `a=fmtp:`、`a=rtpmap:` 或两者描述编解码器和语音参数。 |
| 语音媒体段的 RTCP | 媒体流使用的 IP 不同于默认 IP 时，按 RFC 3605 选择本 MCPTT 客户端的 RTCP 端口，用 `a=rtcp:` 标明。只改变端口不触发本项。 |
| 话权控制媒体段 | `m=` 的媒体类型为 `application`，协议为 `udp`，格式为 `MCPTT`；`a=fmtp:MCPTT` 给出 TS 24.380 所定参数。 |

语音和话权的两个 `m=` 端口，原文分别指 MCPTT 组语音和 MCPTT 组媒体话权控制实体所用端口。本条不把它们定为 `8809`，也不给具体编解码器、载荷类型值或话权参数。

**仅在本端已生成 MIKEY-SAKKE `I_MESSAGE` 时**，按 RFC 4567 在 SDP **offer** 的 `a=key-mgmt` 属性中以 `mikey` 携带它。本条不要求每次都生成，也不把这个动作规定给 answer。

SDP 有这些字段，不代表终接端可建媒体或本端获准发言。要判断实际建呼或应答，按[自动私呼](offnetwork-private-auto-control.md)或[手动私呼](offnetwork-private-manual-answer.md)进入；已建自动私呼的清理见[释放](offnetwork-private-release.md)。密钥生成、分发和验证另见[离网私呼密钥](../security/offnetwork-private-key-protection.md)。

查 SETUP REQUEST、ACCEPT 和 REJECT 的必带与可选字段，见[三种私呼 MONP 消息](offnetwork-private-monp-message-contents.md)；此处仍负责承载与 SDP 规则。
