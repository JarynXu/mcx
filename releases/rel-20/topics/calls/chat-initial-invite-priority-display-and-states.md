# 已归属但尚未加入聊天组时，收到紧急或紧迫险情邀请，客户端要显示什么、改哪些状态？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.6。这里处理的是受限聊天组呼的**初始 SIP INVITE**。客户端已归属该组，但尚未加入组呼。以下两条分支只在[没有按前面的步骤拒绝邀请](chat-incoming-priority-invite-eligibility-and-rejection.md)时适用。

**先看紧急指示（步骤 3）。** 客户端检查请求的 `application/vnd.3gpp.mcptt-info+xml` 正文。如果 `<mcpttinfo>` 下的 `<mcptt-Params>` 中 `<emergency-ind>` 为 `true`：

- 客户端宜向用户提示“收到紧急组呼邀请”，并显示两个不同的标识：从 `<mcptt-calling-user-id>` 取紧急组呼发起人的 MCPTT ID，从 `<mcptt-calling-group-id>` 取处于紧急状态的组标识。若 `<alert-ind>` 也为 `true`，还宜显示紧急告警及其相关信息。
- 客户端须把紧急组状态设为 `MEG 2: in-progress`，把紧迫险情组状态设为 `MIG 1: no-imminent-peril`，把紧迫险情组呼状态设为 `MIGC 1: imminent-peril-gc-capable`。这三项不以 `<alert-ind>` 为条件。

**紧急分支不成立，再看紧迫险情指示（步骤 4）。** 原文在步骤 3)d) 末尾用 *otherwise* 接到步骤 4。如果同一正文路径内的 `<imminentperil-ind>` 为 `true`，客户端宜提示“收到紧迫险情组呼邀请”，并从上述两个字段分别显示紧迫险情组呼发起人的 MCPTT ID 和处于紧迫险情的组标识。此分支须将紧迫险情**组状态**设为 `MIG 2: in-progress`，没有为紧迫险情**组呼状态**（MIGC）指定新值。

这里的显示动作是建议（should），相应的状态设置是要求（shall）。同一份初始 INVITE 不按步骤 3、4 先后套用两组状态设置。这一顺序不要移用到[已有会话收到 re-INVITE](chat-reinvite-emergency-and-imminent-peril-true.md)的流程。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.6 步骤 3)a)–d)、4)a)–b)。要查同一条初始 INVITE 的应答，见[如何接受邀请并发送 200 OK](chat-initial-invite-client-acceptance-and-200.md)。
