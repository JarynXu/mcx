# 离网 MCPTT 广播组呼怎样发起，发起端要启动哪些定时器？

发起端在 **B1** 收到本机用户的发起指示后，须构造并发送 `GROUP CALL BROADCAST`，按自己的 SDP 建立媒体，启动 **TFB2（广播重传）和 TFB1（最长持续时间）**，进入 **B2**。

客户端先按 §10.2.1.1.2 生成并保存[本次呼叫的 SDP](off-network-group-session-description.md)，在 0 至 65535 之间均匀随机取数作为呼叫标识。发起者是本机用户的 MCPTT ID，当前呼叫类型设为 `BROADCAST GROUP CALL`。按 §15.1.20 构造广播消息时，呼叫标识、呼叫类型、发起者 MCPTT 用户 ID、MCPTT 组 ID 和 SDP 都填写本次呼叫对应的已存值。

发送前，客户端须按 TS 24.483 为离网 MCPTT 广播呼叫规定的值设置 ProSe 逐包优先级，以**发起方话权参与者**按 TS 24.380 §7.2 启动话权控制。随后按 [§10.2.1.1.1](off-network-group-monp-transport.md) 发送广播消息，再建立媒体并启动两个定时器。接收端有另一套[等待用户或直接入呼的条件](off-network-broadcast-group-call-incoming.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.3.2.4.1 步骤 1–12。
