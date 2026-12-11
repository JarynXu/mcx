# 聊天组呼的紧迫险情撤销请求成功或被拒后，客户端怎样更新 MIG 和 MIGC？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.5。MCPTT 客户端在按需或预建立会话中发出 SIP re-INVITE，要求撤销聊天组正在进行的紧迫险情；以下处理针对这条请求的响应。

**收到 2xx。** 客户端须按 TS 24.380 与用户面交互，并更新两个不同的状态：组的紧迫险情状态设为 `MIG 1: no-imminent-peril`，组的紧迫险情组呼状态设为 `MIGC 1: imminent-peril-gc-capable`。这段没有要求结束组呼。

**收到 4xx、5xx 或 6xx。** 先检查**响应**。以下任一条件成立，客户端就须把组的紧迫险情状态设为 `MIG 2: in-progress`：

- 响应里有 `application/vnd.3gpp.mcptt-info+xml` 正文，其中的 `<imminentperil-ind>` 为 `true`；
- 响应里没有带 `<imminentperil-ind>` 的这种正文。无这种正文、或有这种正文但没有该元素，均符合此项。

如果指示元素存在且只给出 `false`，它既不是 `true`，也不算缺失；这段没有为此指定 MIG 值，也没有给拒绝响应指定 MIGC 值。拒绝响应段末的注 2 说明这里处理的是撤销请求遭拒，不把上述两个条件扩大成所有拒绝响应。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.5 的 2xx 响应段步骤 1)–3)、4xx/5xx/6xx 响应段步骤 1)a)–b) 及该段末注 2。本条未给 3xx 指定状态变化。

相关：[这条撤销请求怎样携带优先级、Contact 和 SDP](chat-imminent-peril-cancel-priority-contact-and-sdp.md)；若收到的是另一方发来的 re-INVITE 而非响应，见[明确的 false 指示如何改变接收端状态](chat-reinvite-imminent-peril-cancellation.md)。
