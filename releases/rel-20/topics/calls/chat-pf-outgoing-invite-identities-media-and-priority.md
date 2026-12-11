# 按需聊天组呼没有 associated-group-id 时，参与功能怎样填写主叫、媒体和资源优先级？

在这个分支，始发侧参与 MCPTT 功能已确定外发请求的目的地。下面是它**构造给控制侧的 INVITE** 时采用的值，不是由终端重新生成一份信息。

**主叫身份与功能别名分开填。** 参与功能须把主叫用户的 MCPTT ID 填入外发 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-calling-user-id>`（步骤 4）。如果来件该类型的正文中有 `<functional-alias-URI>`，要查该别名是否为这个 MCPTT ID 激活：激活则把收到的值填到外发信息正文的同名元素；状态不是已激活则不带该元素。原文把这项编号为 **11a)**，排在步骤 4、5 之间。注 11 将参与服务器获知别名状态的过程指向 §9A.2.2.2.7。

**SDP offer 以收到的 offer 为依据。** 按 §6.3.2.1.1.1，参与功能须在外发 INVITE 中携带 SDP offer；步骤 5 没有要求逐字复制来件 SDP。

**位置正文与 Content-Type 的拼写不同。** 步骤 6 的前提是来件含有符合附录 F.3 的位置正文。满足此前提时，分两项检查：

| 检查什么 | 尚未完成时须做什么 |
|---|---|
| 相应的 `Content-Type` 头是否已加入 | 加入该头，值按步骤 6)a) 写作 `application/vnd.3gpp.location-info+xml`。 |
| 来件位置正文的内容是否已复制 | 把收到的 `application/vnd.3gpp.mcptt-location-info+xml` 正文内容复制进外发请求中同类型的正文（步骤 6)b)）。 |

头值中的 `location-info` 和正文类型中的 `mcptt-location-info` 按原文分别列出。注 12 另说，**MCPTT 信息正文**（`application/vnd.3gpp.mcptt-info+xml`）已随 §6.3.2.1.3 的请求构造过程复制；这不是说**位置正文**也已经复制。

**收到资源优先级头才触发步骤 7。** 若客户端 INVITE 带有 `Resource-Priority`，参与功能须按 RFC 4412 在外发 INVITE 中加入该头，采用客户端请求中指示的值。注 13 说明，验证该头的职责留给控制 MCPTT 功能。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.3.1.1，无 associated-group-id 分支步骤 4、11a)、5–7 及注 11–13。另见[控制功能 PSI 与网关角色](chat-pf-controlling-psi-and-trust-boundary.md)；隐式话权请求另有[步骤 8 的位置处理与请求转发](chat-pf-implicit-floor-location-and-forward.md)。
