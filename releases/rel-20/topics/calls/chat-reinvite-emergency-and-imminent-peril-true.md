# 受限聊天组呼收到 re-INVITE：紧急或紧迫险情标志为 true 时，客户端怎样提示和改状态？

MCPTT 客户端在受限聊天组呼中收到 SIP re-INVITE。尽管上级标题写的是按需聊天组呼，§10.1.2.2.1.2 明确同时适用于按需会话和预建立会话。以下标志都在请求的 `application/vnd.3gpp.mcptt-info+xml` 正文中，位于 `<mcpttinfo>` 下的 `<mcptt-Params>` 内。

| 标志 | 客户端宜向用户显示（should） | 客户端须设置的状态（shall） |
|---|---|---|
| `<emergency-ind>` 为 `true`（第 1 项） | 紧急组呼发起人的 MCPTT ID，并提示这是紧急组呼。如果同一参数中 `<alert-ind>` 也为 `true`，还宜显示紧急告警提示及相关信息。 | 紧急组状态设为 `MEG 2: in-progress`；紧迫险情组状态设为 `MIG 1: no-imminent-peril`；紧迫险情组呼状态设为 `MIGC 1: imminent-peril-gc-capable`。这三项都不以告警标志为条件。 |
| `<imminentperil-ind>` 为 `true`（第 2 项） | 紧迫险情组呼发起人的 MCPTT ID，并提示这是紧迫险情组呼。 | 紧迫险情**组状态**设为 `MIG 2: in-progress`。第 2 项没有要求把紧迫险情**组呼状态**（MIGC）也设为进行中。 |

两个标志各有自己的判定条件。第 1、2 项没有规定两者同时为 `true` 时哪一个优先。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.1.2 开头、第 1)a)–e)、2)a)–b) 项。若收到的是预安排组呼的 re-INVITE，查[预安排组呼客户端流程](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)。

同一条 re-INVITE 的响应见[怎样生成 200 OK](chat-reinvite-client-ok-contact-and-sdp.md)。
