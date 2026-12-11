# 聊天组呼：终止侧参与功能给客户端发 INVITE 时，地址、身份和会话描述怎么填？

终止侧参与 MCPTT 功能收到聊天组呼邀请，经[准入检查和预建立会话判断](chat-pf-terminating-invite-admission-and-session-reuse.md)后，若继续本流程，须按 §6.3.2.2.3 生成一条发往被邀客户端的 SIP INVITE。**请求发给被邀用户，发件身份填参与功能自己。**

| 出站 INVITE 的内容 | 取值依据 |
|---|---|
| `Request-URI` | 根据来件 `application/vnd.3gpp.mcptt-info+xml` 消息体中的 `<mcptt-request-uri>` 确定被邀用户的 MCPTT ID，填与该 ID 关联的公共用户标识（PUI）。 |
| `P-Asserted-Identity` | 须填终止侧参与 MCPTT 功能的公共服务标识（PSI），不是被邀用户的 PUI。 |
| SDP offer | 须以收到的 SDP offer 为依据，按 §6.3.2.2.1 生成并携带出站 offer。 |
| `Resource-Priority` | 来件有此头字段时，出站请求须带同名头字段，内容与来件相同。 |
| MIME 消息体 | 须按 §6.3.2.2.9 的程序处理来件的 MIME 消息体；不能据此把来件所有内容原样复制。 |

参与功能按 3GPP TS 24.229 将生成的 INVITE 发往被邀 MCPTT 客户端。客户端回 200 时，见[如何生成响应、处理媒体并转发 200](chat-pf-terminating-invite-200-and-media.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.1.3，收到 INVITE 段步骤 5–11。
