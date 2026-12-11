# 离网广播组呼中，TFB2 到期时发起端重发什么？

发起 UE 处于 B2（广播组呼进行中）且广播重传定时器 TFB2 到期时，客户端必须生成并发送 `GROUP CALL BROADCAST`，不是 `GROUP CALL BROADCAST END`。这仍是原来那通呼叫，无须生成新的呼叫标识。

| BROADCAST 消息字段 | 发起端填入的值 |
|---|---|
| `Call identifier` | 保存的呼叫标识 |
| `Call type` | 保存的当前呼叫类型 |
| `Originating MCPTT user ID` | 保存的发起用户 MCPTT ID |
| `MCPTT group ID` | 保存的 MCPTT 组标识 |
| `SDP` | 保存的本次呼叫的 SDP 正文 |

消息按 §15.1.20 生成，按 §10.2.1.1.1 发送。发送后必须重新启动 TFB2，仍留在 B2。这里到期的是重传定时器，不是最长时长定时器 TFB1；本条既没有要求重启 TFB1，也没有给出 TFB2 的具体时长。

[发起用户要求释放时改发 END；终接用户本地退出则不同](off-network-broadcast-group-call-release-and-end.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.3.2.4.9 步骤 1–4（含 1a–1e）。
