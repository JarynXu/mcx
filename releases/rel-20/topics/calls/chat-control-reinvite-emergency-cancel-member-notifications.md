# 聊天组呼撤销紧急状态获准后，已加入和未加入的组成员分别收到什么？

这是控制 MCPTT 功能执行紧急状态撤销的步骤 6。聊天组会话 re-INVITE 的 MCPTT 信息正文中 `<emergency-ind>` 为 `false`，请求按 §6.3.3.1.13.4 获准撤销，且进入此分支时组处于紧急状态。对成员发什么消息，取决于**已经归属的成员是否也已加入这次组呼**。

- **其他已归属、已加入的成员：re-INVITE。** 控制功能须按 §6.3.3.1.6 生成 re-INVITE，按 TS 24.229 向相应成员的 MCPTT 客户端逐个发送。这个流程通知组的紧急状态已撤销；如适用，也通知紧急告警已撤销（注 4）。收到某条出站 re-INVITE 的 **200 (OK)** 时，须按 TS 24.380 与媒体面交互。触发这个动作的是成员客户端的应答，不是此前调整优先级时 UPDATE 的 200。
- **已归属、未加入的成员：MESSAGE。** 对每个这样的成员，控制功能须按 §6.3.3.1.11 生成 SIP MESSAGE，通知用户的紧急呼叫已撤销。须将 `application/vnd.3gpp.mcptt-info+xml` 中的 `<emergency-ind>` 设为 `false`。若步骤 6d 的告警撤销条件也成立，即来件 `<alert-ind>` 为 `false`、获得相应授权且用户仍有未撤销告警，还须将 MESSAGE 的 `<alert-ind>` 设为 `false`。按 TS 24.229 发送 MESSAGE。此分支没有给 MESSAGE 应答规定上述媒体面动作。

[控制功能如何判断撤销权限、区分组状态与告警缓存](chat-control-reinvite-emergency-cancel-auth-and-cache.md)；[加入组呼的客户端收到撤销 re-INVITE 后如何处理](chat-reinvite-emergency-and-alert-cancellation.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.2，步骤 6d–f、注 4。
