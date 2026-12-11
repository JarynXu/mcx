# 按需聊天组呼的 INVITE 成功或失败时，参与功能怎样回应客户端、处理隐式归属？

始发侧参与 MCPTT 功能已转发按需聊天组呼的 INVITE。收到响应后，先分清响应类别；是否完成或取消隐式归属，还要看**本次调用有没有执行过隐式归属程序**。

- **收到 2xx：** 如果本条流程中已执行 §9.2.2.2.12，参与功能须按 §9.2.2.2.13 完成隐式归属。它须按 TS 24.229 将[生成的 200 (OK)](chat-pf-success-response-fields.md)发给 MCPTT 客户端，按 TS 24.380 与媒体面交互，并按 RFC 4028 启动 SIP 会话定时器。发送 200、媒体面交互和启动定时器都不以本次发生隐式归属为条件。
- **收到 4xx、5xx 或 6xx：** 参与功能须按 TS 24.229 生成 SIP 响应，带上收到的 Warning 头字段，再将响应按 TS 24.229 转发给 MCPTT 客户端。若本次调用过 §9.2.2.2.12，还须执行 §9.2.2.2.14，取消这次隐式归属状态变更。

错误响应本身不意味着清除用户原有的全部组归属。本段也没有为 3xx 指定这种错误处理。

请求侧见[未带关联组标识时怎样转发 INVITE](chat-pf-implicit-floor-location-and-forward.md)与[带关联组标识时怎样构造 INVITE](chat-pf-associated-group-invite-and-sdp.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.1.1，收到 2xx 段步骤 7–10、收到 4xx、5xx 或 6xx 段步骤 1–4。
