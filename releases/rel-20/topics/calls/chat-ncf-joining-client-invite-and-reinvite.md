# 客户端加入正在进行的临时聊天组呼时，200 的 Contact 用谁的会话标识？客户端重邀走哪条流程？

**用组的非控制 MCPTT 功能（NCF）生成的 MCPTT 会话标识。** 聊天组会话正在进行，参与 MCPTT 功能为客户端加入会话，向本组 NCF 发来 SIP INVITE。NCF 面向该客户端时须充当控制 MCPTT 功能，按[控制侧的 INVITE 流程](chat-control-invite-identities-and-admission.md)（§10.1.2.4.1.1）处理。这是客户端一侧的职责，不表示 NCF 接管了整场组呼。

§10.1.2.5.1.5 对这次加入明确了两点：

- 构造 **SIP 200 (OK)** 响应时，`Contact` 头中的 MCPTT 会话标识须由 NCF 生成。条文指定的是谁生成，不要求在此刻新建标识。
- 就**会议事件包的订阅**发送 SIP NOTIFY 时，须用 §10.1.3.5.2。该条指定通知怎么发，不表示每个参与者都已订阅。

**如果来件是 MCPTT 客户端发来的 SIP re-INVITE，** §10.1.2.5.1.6 要求 NCF 充当控制功能，走[控制侧的重邀流程](chat-control-reinvite-admission-and-emergency-priority.md)（§10.1.2.4.1.2）。该条没有重列上面针对加入请求的两点。

同样是参与功能发来的 INVITE，若聊天组会话**尚未开始**，见[临时组会话的发起条件](chat-ncf-temp-session-entry.md)。若会话已经在进行，但 INVITE 来自**控制功能**，见[组成组并入聊天组呼时的准入检查](chat-ncf-ongoing-join-admission-and-priority.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.5 引句、第 1–2 项；§10.1.2.5.1.6。
