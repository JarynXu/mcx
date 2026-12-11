# 受限聊天组呼的 re-INVITE 把紧迫险情标志设为 false，客户端显示什么、更新哪些状态？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.2。受限聊天组呼中，MCPTT 客户端在按需会话或预建立会话收到 SIP re-INVITE。步骤 4) 检查请求的 `application/vnd.3gpp.mcptt-info+xml` 正文：`<mcpttinfo>` → `<mcptt-Params>` 下的 `<imminentperil-ind>` 必须明确为 `false`，缺少元素不满足这个条件。

步骤 4)a) **建议显示两项内容**：撤销这次紧迫险情组呼者的 MCPTT ID，以及“这是紧迫险情组呼”的提示。该项没有把后一个提示写成“紧迫险情已撤销”。

客户端**须更新两个状态**（步骤 4)b)、c)）：

| 状态 | 设为 |
|---|---|
| 紧迫险情组状态（MIG） | `MIG 1: no-imminent-peril` |
| 紧迫险情组呼状态（MIGC） | `MIGC 1: imminent-peril-gc-capable` |

步骤 4) 未要求先检查两个状态的原值，也未规定在此释放组呼会话。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.2 步骤 4)。另见[撤销紧急状态时 MEG、MEGC 和 MEA 的不同条件](chat-reinvite-emergency-and-alert-cancellation.md)。

同一条 re-INVITE 的响应见[怎样生成 200 OK](chat-reinvite-client-ok-contact-and-sdp.md)。
