# 已归属但未加入聊天组的客户端，收到紧急或紧迫险情组呼的初始 INVITE 时能拒绝吗？

能。Rel‑20 TS 24.379 V20.1.0 §10.1.2.2.1.6 处理受限聊天组的按需组呼：客户端已归属（affiliated）但未加入（joined）该组，现收到紧急或紧迫险情组呼的初始 SIP INVITE。来件中所谓的紧急、紧迫险情指示，分别指 `application/vnd.3gpp.mcptt-info+xml` 正文里的 `<emergency-ind>` 和 `<imminentperil-ind>`。

**什么情况下可以拒绝？** 步骤 1) 实际列出三种理由，任一项成立，客户端都**可以**拒绝：

- 客户端的资源不足以处理这次组呼。
- 对**特定主叫功能别名**所支持的并发 MCPTT **紧急组呼**数已达上限。上限取自 MCPTT 用户配置档中 `<FunctionalAliasList>` 内的 `<MaxSimultaneousEmergencyGroupCalls>`（配置档见 TS 24.484）。这里不是在数所有别名、所有类型的组呼。
- 其他不在本规范范围内的理由。

步骤 1) 的英文引句用了 `either`，后面实际列出 a)、b)、c) 三项。注 1 说明：若来件含紧急或紧迫险情指示，客户端也可以按本规范未定义的方式选择接受。指示本身不强制接受。

**决定拒绝后怎样回复？** 客户端须向参与 MCPTT 功能回送响应，然后跳过本条余下步骤。步骤 2) 给出两种回复：

- 使用 TS 24.229 规定的适当拒绝码，附上本规范 §4.4.2 规定的警告文本。
- 若用户获准限制披露失败原因，可改回 SIP 480（Temporarily Unavailable），不带警告文本。480 不是所有拒绝的固定响应。

若继续处理请求，见[紧急与紧迫险情指示怎样影响显示和状态](chat-initial-invite-priority-display-and-states.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Stage 3，§10.1.2.2.1.6 条首、指示定义 1)–2)、接收初始 INVITE 后步骤 1)–2) 及注 1。
