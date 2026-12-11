# 临时聊天组呼中，非控制功能何时回 403/106 或 403/120，何时向控制功能发 INVITE？

聊天组呼尚未进行。组的非控制 MCPTT 功能（NCF）收到参与 MCPTT 功能（PF）的 INVITE，通过[前四步的初始检查](chat-ncf-temp-session-entry.md)后，须缓存来件内容，并检查来件是否带 `Resource-Priority` 头。按 TS 24.229 对请求给予优先处理是可选的；有这个头不表示必须优待。（步骤 5–6）

| 检查 | NCF 查谁、查什么 | 何时返回 SIP 403 (Forbidden) |
|---|---|---|
| 步骤 7：加入聊天组呼的权限 | 按 §6.3.5.2，检查 `application/vnd.3gpp.mcptt-info+xml` 正文中 `<mcptt-calling-user-id>` 标识的用户。 | 用户无权加入聊天组会话，须返回 403，按 §4.4 将 Warning 文本设为 `106 user not authorised to join chat group`。 |
| 步骤 8：与关联组的归属关系 | 按 §6.3.6，判断 INVITE 中 MCPTT ID 所指的用户，是否已归属来件同一 MIME 类型正文中 `<associated-group-id>` 所指的组。若未归属，须再按 §9.2.2.3.6 检查该用户是否具备隐式归属该聊天组的资格。 | 只有在这项检查中同时满足「未归属」和「不具备隐式归属资格」，才须以 403 拒绝，按 §4.4 将 Warning 文本设为 `120 user is not affiliated to this group`，并跳过剩余步骤。检查资格本身不等于已经完成归属。 |

步骤 7 引用的请求名称把目的角色写成“控制 MCPTT 功能”；本条开头写的是 PF 发给**非控制**功能的请求。这里保留这个差异，不据此增加一条入站 INVITE。

走到步骤 9–10，NCF 须按 §6.3.4.1.4 **生成**一条面向控制 MCPTT 功能的 SIP INVITE，再按 TS 24.229 **发送**给该控制功能。发出邀请不等于对端已接受：收到 [2xx](chat-ncf-temporary-session-2xx-response.md) 和[其他最终响应](chat-ncf-temporary-session-non2xx-and-invitees.md)分别处理。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.8 接收条件及步骤 5–10。预安排组会话另见[发起权限与归属检查](ncf-temporary-group-call-authorization-and-routing.md)。
