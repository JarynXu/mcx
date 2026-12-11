# 控制功能何时在聊天组呼的 200 里加 Warning 149？收到 ACK 和发送 NOTIFY 各看什么条件？

这是按需聊天组呼建立或加入流程中[发给 INVITE 的 200 (OK)](chat-control-invite-200-answer-and-headers.md)。以下两种情形，都要求控制 MCPTT 功能在 200 的 `Warning` 头中按 §4.4 写入 `149 SIP INFO request pending`：

- **请求了紧急告警，但未获授权（步骤 22）。** INVITE 的告警指示为 `true`，且按 §6.3.3.1.13.1 判断，这次 MCPTT 紧急告警请求未经授权。这里判断的是告警，不是把整个组呼 INVITE 拒绝掉。
- **请求紧迫险情呼叫，但组已处于紧急状态（步骤 23、注 8）。** 来件的 `application/vnd.3gpp.mcptt-info+xml` 中，`<imminentperil-ind>` 为 `true`，且组的进行中紧急状态为 `true`。此时不接受紧迫险情这部分请求，呼叫按更高的紧急优先级获准。

**何时处理 ACK？** 控制功能向发起邀请的 MCPTT 客户端或发起邀请的非控制 MCPTT 功能发送了带上述警告文本的 200；实际收到**针对这个 200** 的 ACK 后，须执行 §6.3.3.1.18。只看到 149，并不能证明已经收到 ACK 或已经发出 INFO。

**谁会收到会议事件 NOTIFY？** 步骤 26 有另外两项条件：这个聊天组会话在请求到来前已经进行，且至少一名参与者订阅了会议事件包。控制功能须按 §10.1.3.4.2 给**所有订阅了该事件包的参与者**发送 SIP NOTIFY。这一步以会话和订阅状态为条件，不以 Warning 149 或收到 ACK 为条件。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.1 步骤 22–23、注 8、步骤 26 及其后的 ACK 段。
