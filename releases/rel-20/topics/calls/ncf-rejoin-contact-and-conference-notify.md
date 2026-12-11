# 组呼重入时，非控制功能回给客户端的 200 Contact 用谁生成的会话标识？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.1.5.3.1。非控制 MCPTT 功能（NCF）收到一条重入用的 SIP INVITE；来件 Request-URI 含有正在进行的 MCPTT 会话的标识。 此时 NCF 在**面向该客户端**的一侧履行控制 MCPTT 功能的职责，须按 §10.1.1.4.5.1 处理重入。不能据此把它认作整场组呼的控制方。

对照 §10.1.1.4.5.1，还要注意本条的两项规定：

1. **组呼重入成功，构造 SIP 200 (OK) 时**，Contact 头中的 MCPTT 会话标识须是 **NCF 生成的会话标识**。来件 Request-URI 用来指向正在进行的会话；响应 Contact 中的标识由谁生成，是另一个问题。（第 1 项）
2. **就会议事件包订阅发送 SIP NOTIFY 时**，NCF 须使用 §10.1.3.5.2 的流程。这项规定针对 NOTIFY 的发送，不表示每名组成员都已订阅。（第 2 项）

## 适用边界

本条没有要求把来件 Request-URI 逐字抄进 200 的 Contact，也没有说明 NCF 必须在收到这次重入请求之后才生成会话标识。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.3.1。

相关：[被引用的重入流程如何检查会话及媒体参数](cf-rejoin-target-overload-and-sdp.md)；[被引用流程何时发送 200 与成员加入通知](cf-rejoin-answer-and-notify.md)；[对照：由 NCF 主动邀请客户端迟入](ncf-invite-client-on-late-entry-notification.md)。
