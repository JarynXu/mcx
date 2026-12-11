# 临时聊天组会话中，控制功能回了 2xx，非控制功能给谁发 ACK，给谁生成 200？

这里有两条 INVITE：聊天组会话尚未进行时，参与 MCPTT 功能先向组的非控制 MCPTT 功能（NCF）发出 INVITE；NCF [完成检查后向控制功能发出另一条 INVITE](chat-ncf-temporary-session-authorization-and-forwarding.md)。控制功能对第二条 INVITE 回 SIP 2xx 时，**NCF 须按 TS 24.229 向控制功能发送 ACK 请求，再按 TS 24.229 为参与功能的第一条 INVITE 生成 SIP 200 (OK)**。本段要求生成这个 200，没有另列它的发送步骤。

NCF 生成的 200 须包含：

| 内容 | 取值依据 |
|---|---|
| SDP answer | 按 §6.3.4.2.1，以收到的 SIP 200 (OK) 中的 SDP answer 为依据。分支入口写的是 **2xx**，步骤 2a 指定 SDP 来源时写的是 **200 (OK)**；条文没有把其他成功码的 SDP 另作规定。 |
| P-Asserted-Identity | 填 **NCF 自身的公共服务标识**，不是控制功能或用户的身份。 |
| Warning | 按 §4.4 填入警告文本 `148 group is regrouped`。 |

随后 NCF 须开始以非控制功能的角色工作，按 TS 24.380 §6.5 与媒体面交互。注 3 区分了信令和媒体：上表的 Warning 属于 SIP 200；只要组仍处于重组状态，媒体面的话权控制消息就带有组已重组的指示。

若控制功能返回的是[非 2xx 最终响应](chat-ncf-temporary-session-non2xx-and-invitees.md)，则走另一分支；该页也说明无论接受还是拒绝，接下来邀请哪些成员。预安排组呼的[临时组会话应答](ncf-temporary-session-200-and-warning-148.md)是另一条款，不能把它的发送步骤套用到这里。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.8，收到 2xx 段步骤 1、2a–c、3 及注 3。
