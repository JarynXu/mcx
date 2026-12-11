# 发起端发出撤销 MESSAGE 后，紧迫险情组状态何时才变为“无险情”？

预安排组没有正在进行的通话。用户要求撤销该组正在生效的紧迫险情，客户端已通过授权检查、[构造好撤销请求](group-imminent-peril-cancel-client-request.md)。此时改变的是 **MIG（组的紧迫险情状态）**：

| 时点 | 发起客户端须做什么 |
|---|---|
| 发送前 | 先设为 `MIG 3: cancel-pending`（等待撤销），再按 TS 24.229 发送 SIP MESSAGE。发送本身不是撤销成功。 |
| 收到这条 MESSAGE 的 SIP 2xx 响应 | 设为 `MIG 1: no-imminent peril`（无紧迫险情）。本条的触发条件是收到成功响应，不是等另一客户端收到通知。 |
| 收到这条 MESSAGE 的 SIP 4xx、5xx 或 6xx 响应 | 设为 `MIG 2: in-progress`（紧迫险情仍在进行）。本条不要求先检查错误响应正文中的险情指示。 |

发送动作和这两类响应都出自 §10.1.6.2.1。它没给 3xx 或等不到响应规定上述状态转换，也没要求改变紧迫险情**组呼**状态（MIGC）。不要套用[组呼仍在进行时 re-INVITE 的响应规则](cancel-in-progress-imminent-peril-at-prearranged-group-client.md)，也不要把本地 MIG 1 当成[其他客户端已收到撤销通知](group-imminent-peril-cancel-client-notification.md)的凭据。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.6.1、§10.1.6.2.1 步骤 7–8 和紧随其后的 2xx、4xx/5xx/6xx 响应段。
