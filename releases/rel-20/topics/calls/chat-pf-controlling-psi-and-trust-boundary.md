# 按需聊天组呼未携带 associated-group-id 时，参与功能怎样确定下一条 INVITE 的 Request-URI？

始发侧参与 MCPTT 功能收到聊天组的 INVITE，信息正文中的 `<session-type>` 为 `chat`。如果来件不含 `<associated-group-id>`，本分支判定 `<mcptt-request-uri>` 中的组标识既不是临时组标识（TGI），也不是基于预配置组重组所得的组标识。正文给出的是**组标识**；外发 INVITE 的 **SIP Request-URI** 要填另一项值。

**先找控制功能，再构造 INVITE。** 参与功能须确定与该组标识关联的控制 MCPTT 功能的公共服务标识（PSI）。随后按 §6.3.2.1.3 生成 SIP INVITE，把步骤 1 得到的 PSI 填入请求行的 Request-URI（步骤 1–3）。

**查不到时，留意原文对呼叫类型的措辞。** 步骤 1 的失败句明确写的是无法识别 *on demand prearranged group call* 的控制功能：须答 SIP 404 (Not Found)，按 §4.4 携带 `Warning` 文本 `142 unable to determine the controlling function`，并停止后续步骤。所在条款标题与入口说的是聊天组呼，失败句却写“预安排组呼”；本版文字没有解释这处差异。

**跨系统时，入口和出口不是同一个概念**（注 6–10）：

- PSI 可以标识主系统或伙伴系统中的控制功能。若控制功能在另一个信任域的伙伴系统，PSI 也可以标识该伙伴系统对主系统开放的**入口** MCPTT 网关服务器。
- 在同一跨信任域条件下，主系统可以让 SIP 请求经本系统的**出口** MCPTT 网关服务器转向伙伴系统。这并不要求把出口网关写成 Request-URI。
- 参与功能如何确定控制功能或伙伴入口网关的 PSI，以及主系统如何把请求经出口网关路由出去，都不在本规范的规定范围内。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.3.1.1，无 associated-group-id 分支开头、步骤 1–3、注 6–10。前置条件见[主叫并发数与隐式组归属](chat-pf-orig-invite-call-and-affiliation-limits.md)。找到目的地后，见[外发 INVITE 的身份、媒体和优先级](chat-pf-outgoing-invite-identities-media-and-priority.md)。若来件含该元素，则查[含关联组标识的分支](chat-pf-associated-group-invite-and-sdp.md)。
