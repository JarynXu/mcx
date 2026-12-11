# 始发侧参与功能转发聊天组呼 INVITE 时，何时复制位置报告，何时用已有位置？

这里处理按需聊天组呼，收到的 INVITE 不含 `<associated-group-id>`。第 8 项只针对一种情况：按 §6.4 判断，来件隐式请求将话权授予始发 MCPTT 客户端。这是请求话权，不代表话权已经授予。

先按**主叫用户的 MCPTT ID** 找到用户配置档（见 TS 24.484）。以下两条都要求档中 `<ruleset>` 的 `<allow-location-info-when-talking>` 为 `true`：

| 位置从哪里来 | 参与功能须怎样处理发出的 INVITE |
|---|---|
| 来件已经带 `application/vnd.3gpp.mcptt-location-info+xml` 正文，且 `<location-info>` 根元素中包含 `<Report>` | 将来件中的这份位置正文复制到发出的 INVITE。 |
| 上一组条件未满足，参与功能自己已有**始发客户端**的位置，且仍满足同一配置条件 | 在发出的 INVITE 中加入该类型的位置正文，`<location-info>` 内含 `<Report>`。 |

参与功能有位置，本身不足以触发第二行；步骤 8 也没有要求它主动定位。第 9 项另行要求按 TS 24.229 转发 INVITE，不以第 8 项产生了位置正文为前提。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.1.1，无 `<associated-group-id>` 分支第 8、9 项。

相关：[同一分支第 6 项的位置正文复制及其他字段](chat-pf-outgoing-invite-identities-media-and-priority.md)；[来件带关联组标识时如何发 INVITE](chat-pf-associated-group-invite-and-sdp.md)；[转发后收到响应时怎样处理](chat-pf-response-delivery-and-implicit-affiliation.md)。
