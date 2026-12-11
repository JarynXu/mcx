# 聊天组呼控制功能收到撤销紧急状态的 re-INVITE，何时回 403，获准后清谁的缓存？

控制 MCPTT 功能处理聊天组会话的 SIP re-INVITE。请求的 `application/vnd.3gpp.mcptt-info+xml` 正文把 `<emergency-ind>` 设为 `false`，表示请求撤销。**一个动作改组的紧急状态，另两个动作分别处理用户的紧急组呼记录和紧急告警记录。三者的条件不同。**

**未经授权（步骤 5）。** 按 §6.3.3.1.13.4 判定无权撤销紧急组呼时，控制功能须拒绝这条 re-INVITE。它须按附录 F.1 在 SIP 403 (Forbidden) 中放入 MCPTT 信息正文，将 `<emergency-ind>` 设为 `true`。如果来件的 `<alert-ind>` 也明确为 `false`，并且该 MCPTT 用户仍有未撤销的紧急告警，响应正文还须带 `<alert-ind>`，取值 `true`。随后按 TS 24.229 发送 403，跳过剩余步骤。这一拒绝分支没有要求组的紧急状态先为 `true`。

**经授权（步骤 6）。** 若 §6.3.3.1.13.4 的判定是有权撤销，且组当前的紧急状态为 `true`，控制功能须先按 §6.3.3.1.19 检查来件是否带有 `Resource-Priority`，取值是否符合**普通优先级组呼**。若缺失或取值不符，须执行 §6.3.3.1.8；收到**对该过程所发 UPDATE 的 200 (OK)** 后，才继续。要求复核的是降回普通优先级，而不是紧急优先级（步骤 6a、注 3）。

| 要改什么 | 控制功能的动作 |
|---|---|
| 组的进行中紧急状态 | 须将该组状态置为 `false`（6b）。 |
| 用户的紧急组呼记录 | 须从缓存中清除 **`<originated-by>` 所指用户**有未结束紧急组呼的 MCPTT ID 记录（6c）。 |
| 用户的紧急告警记录 | 只有来件的 `<alert-ind>` 为 `false`、依 §6.3.3.1.13.3 获准撤销告警，且该用户确有未撤销告警，才执行 6d。正文有 `<originated-by>` 时，清除该元素所指用户的未撤销告警记录；没有时，清除 **re-INVITE 发送者**的该项记录。 |

**来件缺少 `<originated-by>` 时按发送者清缓存**，是 6d 对告警记录的规定。6c 没有给紧急组呼记录规定同样的回退，更没有要求清空整组用户的缓存。

接着看[如何分别通知已加入和未加入的成员](chat-control-reinvite-emergency-cancel-member-notifications.md)。若查的是客户端如何构造请求，见[客户端的撤销权限与告警正文](chat-emergency-cancel-permission-and-alert-body.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.2，步骤 5a–d、6a–d 及注 3。
