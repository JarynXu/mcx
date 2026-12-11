# 临时聊天组呼尚未开始：非控制功能怎样检查参与功能发来的 INVITE，该取哪个组的文档？

先分清来件。这里是**参与 MCPTT 功能**向组的非控制 MCPTT 功能发起请求，聊天组会话尚未进行。注 1 对比另一条发给同一角色的 INVITE：**控制 MCPTT 功能**发来的那一条，其 `Contact` 带 `isfocus`。注 1 没有把这个区别写成拒绝条件。

| 步骤 | 非控制功能检查什么 | 处理 |
|---|---|---|
| 1 | 资源不足以处理请求，或有拥塞风险 | **可以**用 500 拒绝。回 500 时，**非控制功能自己**可以按 RFC 3261 加 `Retry-After`；两个动作都是可选的。未拒绝就继续。 |
| 2 | 媒体参数可接受，而且 SDP offer 提供 MCPTT 语音编解码器 | 两项均满足才继续；否则须回 488。 |
| 3 | `Accept-Contact` 含 `g.3gpp.mcptt`，并且含 `g.3gpp.icsi-ref`，后一个标签包含值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` | 缺少任一项就须回 403，并停止处理。这里检查的不是注 1 的 `Contact`。 |
| 4 | 从 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文读取 `<associated-group-id>` 里的 MCPTT 组 ID | 须按这个 ID 向组管理服务器（GMS）取组文档，并按 §6.3.5.2 作初步处理。检查通过才继续。 |

**初查失败还要再回一次吗？** 注 2 说 §6.3.5.2 **已发出** SIP 响应，没有指定状态码，也没有要求再发一次。注意注 2 写的请求是“参与功能发给**控制功能**的 INVITE”，与本条引言的“发给**非控制功能**”不同；不据此补出一次转发。

检查通过后，见[请求缓存、用户资格与发往控制功能的邀请](chat-ncf-temporary-session-authorization-and-forwarding.md)。若来件实际来自控制功能，应看[另一条 INVITE 的准入检查](chat-ncf-initial-invite-admission.md)。要从客户端一侧区分本次呼叫的组和关联的组成组，见[关联组 ID 的选择](chat-ondemand-invite-regroup-constituent.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.8 引言、步骤 1)–4)、注 1–2。
