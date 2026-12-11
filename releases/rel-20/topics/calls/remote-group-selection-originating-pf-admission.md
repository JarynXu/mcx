# 远程改选组时，发起侧参与功能何时回 500、404 或 403？

A 请求把 B 的已选组改成 G，A 的 MCPTT 客户端会先发一条改选请求；B 随后回报成败时，发的也是一条新的 SIP MESSAGE 请求。**谁发出当前这条 MESSAGE，谁这一侧的参与 MCPTT 功能就是它的发起侧。** 转发前须区分两种消息：请求正文的 `<request-type>` 是 `group-selection-change-request`，结果正文的 `<response-type>` 是 `group-selection-change-response`。两者的 SIP Request-URI 都指向发送端参与功能的公共业务标识，类型元素位于 MCPTT 信息正文的 `<mcpttinfo>/<mcptt-Params>/<anyExt>` 内。

| 参与功能查什么 | 怎么处理 |
|---|---|
| 资源不足以处理请求，或有拥塞风险 | **可**用 SIP 500 拒绝，不是必须拒绝。拒绝时可按 RFC 3261 附 `Retry-After` 并跳过余下步骤。 |
| 收到的 `P-Asserted-Identity` 中的公共用户标识 | 须据此确定发送用户的 MCPTT ID。绑定在业务授权时建立；找不到绑定或绑定过期，须回 SIP 404，`Warning` 为 `141 user unknown to the participating function`，不再继续。 |
| **仅对改选请求**查用户配置档的 `<RemoteGroupSelectionURIList>`（配置档见 TS 24.484） | 没有含至少一个 `<entry>` 的名单，或步骤 3a(ii) 指定的值不匹配其中任何条目，须回 SIP 403，`Warning` 为 `155 user not authorised to change user's selected group`，不再继续。这不是对结果 MESSAGE 的检查。 |

**步骤 3a(ii) 究竟拿哪个字段查名单？** 原文写的是入站 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-request-uri>` 所含的 MCPTT ID。但紧接着的步骤 4 把同一元素称为**组标识**；[发起客户端的填法](remote-group-selection-client-request-and-outcome.md)也是在这里填组 G，把目标用户 B 的 MCPTT ID 放在资源列表正文里。这些条文没有解释差异，不能把步骤 3a(ii) 改述为“查资源列表中的 B”。[客户端发包前的本地授权](remote-group-selection-client-authorization.md)则明确写了 B，是另一项检查。

继续读：[参与功能如何转发并回 SIP 响应](remote-group-selection-originating-pf-forward-and-reply.md)、[控制功能如何检查来件](remote-group-selection-controlling-function-admission.md)。如要看 B 发什么，见[目标客户端的结果 MESSAGE](remote-selected-group-target-outcome-message.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.3.1 引句、步骤 1–3、注 1；消息识别见 §6.3.1.3；字段对照见 §10.1.4.3.1 步骤 4 和 §10.1.4.2.1 步骤 2d(i)、2e。
