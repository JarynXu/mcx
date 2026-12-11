# 临时组会话用哪个组 ID 取组文档，非控制功能随后要缓存和检查什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.5.5：预安排组会话尚未进行，组的非控制 MCPTT 功能（NCF）收到参与 MCPTT 功能发给它的 SIP INVITE。 本页从请求通过接收检查、进入步骤 4) 说起。

**用关联组 ID 取文档。** NCF 要找的是来向 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文。它取 `<associated-group-id>` 中的 MCPTT 组 ID，向组管理服务器取回对应组文档，再按 §6.3.5.2 做初始处理。（步骤 4）

**初始检查通过才往下走。** 检查未通过时，§6.3.5.2 已经应答了这条 INVITE；注 2 说的不是要由临时组会话流程再发一条拒绝响应。（步骤 4、注 2）

检查通过后，NCF **须缓存收到的 SIP INVITE 请求内容**（步骤 5），并**须检查**来件有没有 `Resource-Priority` 头（步骤 6）。两项都是要求；至于是否按 TS 24.229 对请求作优先处理，本步骤只说**可以**。

## 适用边界

步骤 4) 和注 2 没有列出检查失败的具体响应码；步骤 5)–6) 没有规定缓存时长或必须采用哪种优先处理。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.5 步骤 4)–6) 及注 2。

相关：[接着看用户授权、组归属和上行邀请](ncf-temporary-group-call-authorization-and-routing.md)；[回看来件方向和接收检查](ncf-temporary-session-invite-screening.md)；[对照控制功能来件：组文档和缓存条件有何不同？](ncf-prepare-group-document-and-invitations.md)。
