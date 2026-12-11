# 伙伴系统新建预安排组呼时，403 何时带 Warning 128，何时带成员清单？

Rel‑20 TS 24.379 V20.1.0 §10.1.1.5.2.2。组的非控制 MCPTT 功能收到发给它的 SIP INVITE，且本组没有正在进行的预安排组呼。步骤 4、5 都可能产生 403，但 `128 isfocus already assigned` 并非只对应一种原因。

**没有互助关系。** 先从 `P-Asserted-Identity` 的内容识别主 MCPTT 系统。若伙伴系统与该主系统间没有互助关系，须以 403 拒绝，在 `Warning` 头中按 §4.4 写入 `128 isfocus already assigned`，不再执行后续步骤。（步骤 4）

**有受信任的互助关系，且支持 TS 23.379 §10.6.2.4.2 的过程。** 这时仍须按 TS 24.229 生成 403。非控制功能按 §6.3.5.2 查找预安排组的成员：组标识取自来件 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中的 `<mcptt-request-uri>`。（步骤 5a、5b）

- 查到成员：在 403 的 `P-Refused-URI-List` 头按 RFC 5318 填入该组的**已附属成员**。（步骤 5c）
- 查询失败：在 403 的 `Warning` 头按 §4.4 写入 `128 isfocus already assigned`。（步骤 5d）

以上两种查询结果都须将 403 按 TS 24.229 发往**控制 MCPTT 功能**，随后停止处理。成员查询成功不表示 INVITE 被接受。（步骤 5e、5f）

## 适用边界

只看 Warning 头的 128 文本，不能断定伙伴与主系统之间没有互助关系。也不能把已附属成员清单等同于已加入通话的参与者清单。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.2.2。

## 相关主题

- [对照缺少 Accept-Contact 业务标签时的 403](ncf-new-call-invite-screening.md)
- [对照控制功能收到伙伴组响应后的处理](handle-partner-group-invite-response-and-floor-info-at-controlling-function.md)
