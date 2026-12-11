# 非控制功能何时必须先回 183，何时要等受邀客户端响应？

Rel‑20，TS 24.379 V20.1.0（Stage 3）§10.1.1.5.2.2：预安排组呼尚未进行，组的非控制 MCPTT 功能（NCF）收到控制 MCPTT 功能发给它的 SIP INVITE。NCF 已从组管理服务器取回组文档并通过初始检查。

**组文档中有 `<on-network-required>` 成员。** NCF 须按 §6.3.4.2.2.1 给控制功能的这条 INVITE 回 SIP 183（Session Progress）。在 183 的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<required>` 必须为 `true`。用来判断的是组文档里按 TS 24.481 标记的成员，还不是客户端的应答结果。（步骤 10）

**组文档中没有任何这样的成员。** 是否现在回 183 由本地策略决定；可以按 §6.3.4.2.2.1 发送。步骤 11 没有规定要把 `<required>` 写成 `false`。

**还没回上游，就等下游。** 若 NCF 没有按步骤 10 或 11 向控制功能发出响应，它须等到受邀客户端之一返回首个 SIP 临时响应或首个 SIP 200（OK），才能回答控制功能发来的 INVITE。这里说的是哪一侧的响应先到，不是等待一个固定时长，也没有说下游返回什么，上游就照发什么。（步骤 13 后的等待段）

## 适用边界

该等待段没有给出定时器、超时值或超时动作；不能用这个等待条件推导返回上游的具体状态码。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.2.2。

## 相关主题

- [先查组文档和受邀名单从哪里来](ncf-prepare-group-document-and-invitations.md)
- [客户端回 183 或 200 后，非控制功能对客户端一侧怎么处理？](ncf-handle-client-invite-responses.md)
