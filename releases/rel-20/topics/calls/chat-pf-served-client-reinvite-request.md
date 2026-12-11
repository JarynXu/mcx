# 聊天组客户端发来 re-INVITE，参与功能何时拒绝，转发时用哪份 SDP？

3GPP TS 24.379 V20.1.0（Rel‑20，Stage 3）§10.1.2.3.1.2。这里是**参与 MCPTT 功能从所服务的聊天组客户端收到 re-INVITE**，按需会话和预建立会话都适用。

先看能不能处理这个请求：

- **资源不足以处理，或有拥塞风险：**参与功能**可**回 SIP 500；是否按 RFC 3261 在该 500 中带 `Retry-After` 也是可选的。步骤 1 原文将拒绝对象写作“SIP INVITE request for terminating participating MCPTT function”，与本条标题及接收条件的 re-INVITE 方向表述不一致。注 1 说明，若来件的 `application/vnd.3gpp.mcptt-info+xml` 正文中 `<emergency-ind>` 为 `true`，参与功能可选择接受，方法不在本规范范围内；不是必须接受。
- **未在上一步拒绝：**须检查媒体参数是否可接受，以及来件 SDP offer 是否提供 MCPTT 话音编解码器。任一条件不满足就**须回 SIP 488**；两项都满足才继续（步骤 2）。对已关联组呼的预建立会话，注 2 预期来件 offer 的话音流、发言权控制实体这两个媒体描述段与既有会话协商的一样；这不是另一条“不同就回 488”的规则。

通过检查后，参与功能按 §6.3.2.1.9 生成出站 **re-INVITE**，把发起用户的 MCPTT ID 写入上述类型正文的 `<mcptt-calling-user-id>`。步骤 4 的请求名写作 SIP INVITE；步骤 3 生成、步骤 8 转发的均为 re-INVITE。出站 SDP offer 的依据由会话类型决定：

| 在哪种会话内收到 re-INVITE | 出站 offer 以什么为基础 |
|---|---|
| 按需会话 | 本次入站 re-INVITE 的 SDP offer，按 §6.3.2.1.1.1 构造（步骤 5）。 |
| 预建立会话 | 该预建立会话**此前已协商的 SDP**，按 §6.3.2.1.1.2 构造（步骤 6）。 |

来件若有 `Resource-Priority`，出站请求须带上内容相同的头。**参与功能负责复制，控制 MCPTT 功能判断有效性**（步骤 7、注 3）。参与功能最后按 TS 24.229 转发出站 re-INVITE（步骤 8）。

[转发后收到 2xx 或 403 时如何回给客户端](chat-pf-served-client-reinvite-responses.md)；[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.3.1.2 请求步骤 1–8、注 1–3。
