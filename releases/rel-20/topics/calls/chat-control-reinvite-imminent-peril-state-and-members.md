# 聊天组呼收到紧迫险情重邀后，控制功能该发 MESSAGE、re-INVITE 还是 INVITE？

控制 MCPTT 功能收到带紧迫险情指示的 re-INVITE，已进入[紧迫险情流程的步骤 2 并完成优先级检查](chat-control-peril-reinvite-admission-and-priority.md)。接下来先看**组是否已处于紧迫险情状态**，再区分成员是否已加入通话。

**组已处于紧迫险情状态，且该用户给出新的紧迫险情指示（2b）。** 控制功能须按 §6.3.3.1.11 为每个**其他已归属成员**生成 SIP MESSAGE，通知该用户的新指示。它须将 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<imminentperil-ind>` 置为 `true`，按 TS 24.229 发送。这里按归属选收件人，不要求已经加入通话。控制功能还须记下该 MCPTT 用户发起了紧迫险情呼叫。

**组的紧迫险情状态原为 `false`（2c）。** 控制功能须先将组的该状态置为 `true`，再按成员与通话的关系处理：

| 成员 | 控制功能的动作 |
|---|---|
| 其他已归属且已加入的参与者 | 按 §6.3.3.1.15 为紧迫险情组呼生成 re-INVITE。 |
| 已归属但未加入的成员 | 按 §6.3.3.1.7 生成紧迫险情组呼 INVITE，按 TS 24.229 逐人发往客户端。收到对**这条 INVITE** 的 SIP 200 (OK) 后，按 TS 24.380 与媒体面交互。 |

控制功能也须记下该用户发起了紧迫险情呼叫。步骤 2c ii 对已加入者写的是生成 re-INVITE；上述逐人发送和 200 后的媒体处理列在 2c iii，不能移到已加入者一侧。此处也没有规定启动紧急组呼的 TNG2。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.3 步骤 2b–c。若来件是建立或加入聊天组呼的初始 INVITE，见[初始邀请的紧迫险情处理](chat-control-invite-imminent-peril-state-and-members.md)。
