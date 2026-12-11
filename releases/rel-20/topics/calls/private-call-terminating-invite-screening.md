# 在网带话权私呼到了被叫端，什么时候可以拒绝？紧急来电改变谁的状态？

被叫 MCPTT 客户端收到按需建呼的初始 SIP INVITE，按 TS 24.229 的多媒体会话终接程序处理，再看本条列出的条件。**收到紧急私呼时，客户端须设置的是这通私呼的紧急优先级（MEPP），不是整个组的紧急状态，也不表示用户已接听。**

**先判断是否拒绝。** 客户端已经占用另一会话且同时会话数超过私呼上限 `<MaxCall>`、资源不足，或有本规范范围以外的其他理由时，可以拒绝；不满足这些条件则继续。决定在这一步拒绝，就须向参与 MCPTT 功能回送适当拒绝码（TS 24.229）和警告文本（§4.4.2），然后停止本条其余步骤。若 `<allow-failure-restriction>` 授权用户不透露失败原因，也可改回不带警告文本的 **480**。这个 480 不表示用户一定长时间没接。

**继续处理紧急私呼。** 若 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<mcpttinfo>/<mcptt-Params>/<emergency-ind>` 为 `true`：

- 客户端宜显示紧急私呼来电及 `<mcptt-calling-user-id>` 中的主叫 MCPTT ID；若 `<alert-ind>` 也为 `true`，还宜显示紧急告警及关联信息。显示提示是建议，不是设置状态的前提。
- 若会话为先接先通（`<session-type>` 为 `first-to-answer`），客户端须先暂存当前 MEPP，供本端未被选中时恢复。然后，无论是否先接先通，都须把**这通私呼**的 MEPP 置为 `MEPP 2: in-progress`。注 1 另说，遇到紧急指示，**参与 MCPTT 功能**可以选择接受；它没有要求被叫用户自动接听。

步骤 7–7C 还允许显示其他来电信息：客户端可以显示邀请方的 MCPTT ID；若提供了功能别名或转接历史，也可以显示（转接历史取自 `<forwarding-immediate-list>` 和 `<forwarding-other-list>`）。有 `<remotely-initiated-call-request-ind>` 元素时，可以提示本次来电源自远程发起的请求。它还可以检查 `Resource-Priority` 头字段；针对该字段的进一步动作不在本规范范围内。

[先接先通忙线或超时回什么，手动和自动开始怎么选](private-call-terminating-answer-mode.md)；[取消或释放后怎样恢复旧 MEPP](private-call-terminating-cancel-and-bye.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.2 初始 INVITE、步骤 1–3、6–7C 及注 1–2。
