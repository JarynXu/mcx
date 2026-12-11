# 在预建立会话中发起或加入聊天组呼，REFER 发给谁，组标识放在哪？

客户端先查目标组的组文档：`<list-service>` 内的 `<preconfigured-group-use-only>` 是否存在？如果存在且为 `true`，客户端宜提示用户这个组不允许呼叫，并且必须跳过余下流程。没有触发这个停止条件，不等于后续的紧急呼叫权限也已经满足。

继续时，客户端须在 SIP 对话外生成 REFER。它复用的是预建立会话，REFER 本身不在原对话内。请求按 RFC 3515（经 RFC 6665、RFC 7647 更新）及 TS 24.229 的 UE 流程构造。寻址分三处：

| 位置 | 填写的内容 |
|---|---|
| REFER 的 `Request-URI` | 预建立会话的会话标识。 |
| REFER 的 `Refer-To` | 一个 `cid` URL（RFC 2392），指向 `application/resource-lists+xml` MIME 正文（RFC 5366）；步骤 2 还要求将 `Content-ID` 头设为这个 `cid` URL。 |
| 资源清单的条目 | 在 `<resource-lists>` → `<list>` 中放**一个** `<entry>`。其 `uri` 属性取聊天组标识，并在这个 SIP URI 的 headers 部分加入步骤 3 所列参数。 |

条目 URI 内须有两项 `Accept-Contact`：一项带 `g.3gpp.mcptt`，另一项带 `g.3gpp.icsi-ref`，取值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。两项各带 `require`、`explicit` 参数，遵循 RFC 3841。同一 URI 内还有名为 `body` 的参数。注 1 说明，这些 headers 参数中的非 ASCII 字符采用转义表示。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.2.1，首段、REFER 构造步骤 1)–3)c) 及注 1。

相关：[条目内的业务正文和组标识](chat-preest-refer-identity-regroup-and-extensions.md)；[条目内何时需要 SDP 和位置](chat-preest-refer-sdp-floor-and-location.md)；[对照预安排组对该流程的改写](originate-prearranged-group-call-over-pre-established-session-at-client.md)；[对照按需会话的初始 INVITE](chat-on-demand-group-use-and-invite-entry.md)。
