# 客户端撤销紧急私呼的紧急状态后，收到 2xx 或错误响应，各改哪些状态？

在网带话权私呼中，客户端已经[发出撤销 re-INVITE](private-call-emergency-cancel-request.md)。按需会话和预建立会话都适用。此处有三种不同的状态：**MEPP 是这通私呼的紧急优先级，MEPC 是私呼的紧急呼叫状态，MPEA 是紧急告警状态。**

**收到 2xx：** 客户端须按 TS 24.380 与用户面交互，将 MEPP 设为 1（无紧急优先级）、MEPC 设为 1（可进入紧急私呼）。告警不随这两项自动清除。要依本条把告警设为 MPEA 1（无告警），还须同时满足：

- 告警原为 MPEA 4（等待撤销）。
- **发出的 re-INVITE** 的 `application/vnd.3gpp.mcptt-info+xml` 中没有 `originated-by`。
- §11.1.1.2.1.4 的 2xx 步骤 4 原文写的是**对优先组呼请求的 2xx 响应**，其中没有 §4.4 指定、警告文本中 `mcptt-warn-code` 为 `149` 的 `Warning` 头字段。此处保留“组呼”的原文限定，也不把它理解成不能有任何 `Warning`。

**收到 4xx、5xx 或 6xx：** 先看错误响应有无 `application/vnd.3gpp.mcptt-info+xml`，再分别判断优先级和告警。

| 条件 | 客户端必须执行的动作 |
|---|---|
| 响应的上述正文中 `emergency-ind=true` | 私呼优先级设为 MEPP 2（进行中）。 |
| 响应的上述正文中 `alert-ind=true`，且**发出的请求**的同型正文没有 `originated-by` | 告警设为 MPEA 3（已发起）。这项与上一项分别判断。 |
| 响应**没有该类型的 MIME 正文** | 设 MEPP 2；MPEA 恢复到进入撤销流程前的值。有该类型正文但缺少某个元素，不等于没有该类型正文。 |

注 2 说明撤销被拒时，会话仍以紧急私呼级优先级继续。不要把这个说明当作每种错误响应都要重置全部状态的指令。

**另收到 SIP INFO：** 这是新请求，不是对撤销的响应。条款末段的触发条件写的是：`Request-URI` 含有标识**进行中的组会话**的 MCPTT 会话 ID；满足时须按 §6.2.8.3.7 处理。不能把这个条件默改成任何私呼会话 ID。

[把普通私呼升级为紧急私呼时如何处理响应](private-call-emergency-upgrade.md)；[Stage 1 如何区分私呼优先级、用户紧急状态和告警](emergency-private-call-state.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.4 的 2xx 步骤 1–4、4xx/5xx/6xx 步骤 1–3、注 2 及末段 INFO。
