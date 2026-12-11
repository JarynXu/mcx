# 按需聊天组呼的控制功能如何识别 INVITE 里的主叫、目标组和被叫？哪些来件须拒绝？

本流程同时适用于新建按需聊天组呼和加入已有聊天组呼。控制 MCPTT 功能收到的是发给组控制功能、组标识指向聊天组的 SIP INVITE。

先看报文方向。同一个 `<mcptt-request-uri>` 在下表的两条 INVITE 里标识的对象不同；这里读的是 `application/vnd.3gpp.mcptt-info+xml` 正文，不是 SIP 请求行。

| 方向 | 正文元素 | 本条用它指什么 |
|---|---|---|
| 控制功能收到 INVITE | `<mcptt-calling-user-id>` | 发起请求的用户的 MCPTT ID |
| 控制功能收到 INVITE | `<mcptt-request-uri>` | 目标组的组标识 |
| 控制功能向被叫用户发 INVITE | `<mcptt-request-uri>` | 被叫用户的 MCPTT ID |

来件中的“紧急指示”指 `<emergency-ind>`，“告警指示”指 `<alert-ind>`，也都在上述类型的正文中。

**资源不足与头字段不符，处理不同。** 控制功能因资源不足无法处理，或发现拥塞风险时，可以用 SIP 500 拒绝并停止；这条 500 可按 RFC 3261 带 `Retry-After`。注 1 允许控制功能对 `<emergency-ind>` 为 `true` 的请求选择接受，如何作出选择不在本规范范围内。

对进入步骤 2 的请求，下列任一条件成立就**须回 403 并停止处理**：

- `Accept-Contact` 缺少 `g.3gpp.mcptt`；
- `Accept-Contact` 未包含取值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref`；
- `Contact` 中反而出现了 `isfocus`。

进入步骤 3 后，只要入站业务正文**含有** `<emergency-ind>` 或 `<imminentperil-ind>`，就须按 §6.3.3.1.17 验证请求。这一步看元素是否存在，没有要求值为 `true`；单有 `<alert-ind>` 也不是本步骤列出的触发条件。

接下来要看[该组的文档或重组记录](chat-control-invite-group-document-and-regroup.md)。始发参与功能在此前处理客户端 INVITE 时，身份查找走[另一条路径](chat-pf-orig-invite-admission-and-identity.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.1 术语定义 1)–5)、接收条件、步骤 1)–3) 及注 1。
