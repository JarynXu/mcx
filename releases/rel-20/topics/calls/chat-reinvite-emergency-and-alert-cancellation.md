# 受限聊天组呼的 re-INVITE 撤销紧急状态时，哪些客户端须清除告警？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.2。受限聊天组呼中，MCPTT 客户端在按需会话或预建立会话收到 SIP re-INVITE。步骤 3) 的前提是：请求的 `application/vnd.3gpp.mcptt-info+xml` 正文在 `<mcpttinfo>` → `<mcptt-Params>` 下明确给出 `<emergency-ind>` 为 `false`。

**组的紧急状态要复位，接收用户自己的告警未必清除。** 客户端宜显示撤销紧急组呼者的 MCPTT ID，并须把紧急**组状态**设为 `MEG 1: no-emergency`。紧急**组呼状态**则要看原值：原为 `MEGC 3: emergency-call-granted` 时，须改为 `MEGC 1: emergency-gc-capable`。这些处理不以告警标志为前提（步骤 3)a)、c)、d)）。

**告警另有三层条件**（步骤 3)b)）：

1. 同一参数组内的 `<alert-ind>` 也明确为 `false`：宜提示告警已撤销，并显示**撤销告警者**的 MCPTT ID。
2. 在上述条件下，请求的 MCPTT 信息正文还含 `<originated-by>`：宜另行显示该元素中的 MCPTT ID，即**最初发起告警者**的 ID。
3. 该 ID 与**接收用户**的 MCPTT ID 相同：客户端须把本机紧急告警状态设为 `MEA 1: no-alert`。这里比较的是发起人，不是撤销人。

未携带某个指示元素，不等于该元素明确为 false。步骤 3) 没有要求所有收到撤销通知的客户端都清除本机告警，也没有规定结束 SIP 会话。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.2 步骤 3)。若撤销的是紧迫险情，见[紧迫险情的显示和两个状态](chat-reinvite-imminent-peril-cancellation.md)。

同一条 re-INVITE 的响应见[怎样生成 200 OK](chat-reinvite-client-ok-contact-and-sdp.md)。
