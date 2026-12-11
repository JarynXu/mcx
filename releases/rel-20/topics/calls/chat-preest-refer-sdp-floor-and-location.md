# 预建立聊天组呼的 REFER 什么时候带 SDP offer，什么时候还要带位置报告？

MCPTT 客户端用预建立会话发起或加入聊天组呼。以下两项都在资源清单条目 URI 的 `body` 参数里，条件不同：

| 要带的正文 | 触发条件 |
|---|---|
| 含 SDP offer 的 `application/sdp` | 预建立会话参数需要修改，**或者**需要隐式话权控制；相应条件见 §6.4（步骤 3)c)i)）。 |
| 含位置报告的 `application/vnd.3gpp.mcptt-location-info+xml` | **同时满足**：需要隐式话权控制；按主叫用户的 MCPTT ID 标识的用户配置档中，`<ruleset>` 的 `<allow-location-info-when-talking>` 为 `true`。报告须在 `<location-info>` 根元素内包含 `<Report>`。步骤 3)c)iii)B) 提到的信息正文写作 `application/vnd.3gpp.mcptt-info`，用户配置档见 TS 24.484。 |

比如，只要修改预建立会话参数，即使不要求隐式话权，本项也要求 SDP offer；仅凭参数修改不能推出须带位置报告。这里的步骤 3)c)iii) 没有把“本次请求还没带位置信息”列为第三个条件。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.2.1，步骤 3)c)i)、iii)。

相关：[REFER 的寻址与内嵌 body 位置](chat-preest-refer-eligibility-and-addressing.md)；[同一条目内的会话、组成组和用户字段](chat-preest-refer-identity-regroup-and-extensions.md)；[下一步：判断紧急、紧迫险情和优先级条件](chat-preest-refer-priority-permission-and-state.md)。
