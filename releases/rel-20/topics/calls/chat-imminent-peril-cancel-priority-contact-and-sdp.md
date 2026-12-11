# 聊天组呼撤销紧迫险情的 re-INVITE，要带什么优先级、Contact 标签和 SDP？

Rel‑20，TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.5。用户要求撤销聊天组的紧迫险情且有权撤销时，按需会话和预建立会话都须在 re-INVITE 中带 `Resource-Priority` 头，并遵守 §6.2.8.1.12。请求的 `Contact` 头须按 RFC 3840 携带 `g.3gpp.mcptt` 媒体特性标签（步骤 3、5）。

**两种会话都须提供 SDP offer。** 区别在于怎样填写：

| re-INVITE 从哪种会话发出 | SDP offer 的依据 |
|---|---|
| 按需会话 | 按 TS 24.229，并采用本规范 §6.2.1 的补充规定（步骤 6）。 |
| 预建立会话 | 按 TS 24.229，以该预建立会话已协商的参数为基础（步骤 7）。 |

步骤 7 后的注 2 点名预建立会话的两个媒体级描述段：本次提出的 MCPTT 语音媒体流，以及媒体话权控制实体。预期它们各自与该会话已协商的对应段相同；注释没有要求整份 SDP 逐字不变。

客户端须按 TS 24.229 发送 re-INVITE（步骤 8）。本段描述的是发出撤销请求，不代表撤销已经成功。

相关：[撤销权限、组标识和发起人标识](chat-imminent-peril-cancel-permission-and-identity.md)；[收到响应后，客户端怎样处理撤销结果](chat-imminent-peril-cancel-response-at-client.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.5 步骤 3、5–8 及步骤 7 后的注 2。
