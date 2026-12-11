# 聊天组呼撤销紧迫险情状态后，谁收到 re-INVITE，谁收到 MESSAGE？

在聊天组会话中，来件 re-INVITE 的 MCPTT 信息正文将 `imminentperil-ind` 设为 `false`。若请求按 §6.3.3.1.13.6 获准、组原有的进行中紧迫险情状态为 `true`，控制 MCPTT 功能先[核对优先级、更新组状态和用户缓存](chat-control-peril-reinvite-cancel-auth-and-state.md)，再按成员是否已加入会话区分通知。

| 接收者 | 发什么 | 媒体面何时动作 |
|---|---|---|
| **其他**已归属且已加入的组成员 | 按 §6.3.3.1.15 生成 SIP re-INVITE，按 TS 24.229 逐个发往成员的 MCPTT 客户端。 | 收到对**该成员这条 re-INVITE** 的 SIP **200 (OK)** 后，须按 TS 24.380 与媒体面交互。 |
| 已归属但**未加入**的组成员 | 为每个成员按 §6.3.3.1.11 生成 SIP MESSAGE，通知**该 MCPTT 用户**的紧迫险情呼叫已撤销；在 `application/vnd.3gpp.mcptt-info+xml` 中将 `imminentperil-ind` 设为 `false`，按 TS 24.229 发送。 | 步骤 4e 未规定收到 MESSAGE 的响应后与媒体面交互。 |

这里有两种 200，不可互换。步骤 4a 在优先级不符时等 **UPDATE 的 200** 才继续撤销；步骤 4d 等对**发往成员的 re-INVITE 的 200**，才进行该成员对应的媒体交互。

用词差异：注 4 提到 *in-progress emergency group state* 和 *MCPTT emergency alert if applicable*；步骤 4d–e 处在紧迫险情撤销流程，并未据此要求重置紧急组状态或清理紧急告警。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.3 步骤 4 引句、4a)ii)、4d–e、注 4。
