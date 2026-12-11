# 在网带话权私呼怎样升级为紧急私呼？何时才算获准？

用户要求升级的是**已经进行的私呼**。客户端在现有会话内按 TS 24.229 生成 SIP re-INVITE，按需会话和预建立会话都适用。发出 re-INVITE 表示提出请求，不能据此判定紧急私呼或告警已获确认。

## 请求中的紧急指示、告警和位置

须带 `application/vnd.3gpp.mcptt-info+xml`，依 §6.2.8.3.2 填写。若呼叫在 MEPC 1（可进入紧急私呼），且按 §6.2.8.3.1.1 判为已授权的紧急私呼请求，客户端须设置尚未设置的 MCPTT 紧急状态，写入 `emergency-ind=true`，将呼叫置为 MEPC 2（已请求）。私呼优先级若不是 MEPP 2（进行中），则置为 MEPP 4（等待确认）。

在上述条件下，**用户还要求发紧急告警且有相应权限**（§6.2.8.3.1.3），须写 `alert-ind=true`、将告警设为 MPEA 2（等待确认），并按 §6.2.9.1 加入紧急告警专用位置。用户**没有要求**发送告警时，须写 `alert-ind=false`。“已要求但没有权限”不是这后一条的条件。

客户端还须加入 `Resource-Priority`（§6.2.8.3.3），用当前已建立的媒体参数作 SDP offer。使用与私呼关联的预建立会话时，注中预期所报 MCPTT 语音流和媒体话权控制实体的媒体描述段与既有协商相同。

需要隐式话权请求时，须按 §6.4 指示。若主叫用户配置的 `ruleset` 中 `allow-location-info-when-talking=true`，并且 **re-INVITE 尚未包含位置信息**，须补上 `application/vnd.3gpp.mcptt-location-info+xml`，在 `location-info` 根元素内放入 `Report`。这个话权步骤不重复已有位置。完成适用步骤后，按 TS 24.229 发出请求。

## 响应怎样改变状态？

- **2xx：** 客户端须按 TS 24.380 与用户面交互，并执行 §6.2.8.3.4。若当前为 MEPC 2 或 MEPC 3，须将尚未设为 MEPP 2 的私呼优先级设为 MEPP 2，将呼叫设为 MEPC 3（已获准）。在同一状态条件下，若告警为 MPEA 2，且对优先**私呼**请求的 2xx 不含 §4.4 所述、警告文本中 `mcptt-warn-code` 为 `149` 的 `Warning`，须将告警设为 MPEA 3（已发起）。
- **4xx、5xx 或 6xx：** 依 §6.2.8.3.5，若当前为 MEPC 2 或 MEPC 3，须把呼叫设回 MEPC 1。私呼优先级只有在 MEPP 4 时才依该步设回 MEPP 1（无紧急优先级）；若**已发请求**的上述 MCPTT 信息正文带 `alert-ind=true`，须把告警设为 MPEA 1（无告警）。
- **另收到 SIP INFO：** §11.1.1.2.1.5 的末段和撤销条款一样，写的是 `Request-URI` 含标识进行中**组会话**的 MCPTT 会话 ID 时须按 §6.2.8.3.7 处理。这不是升级响应，也不是所有私呼 INFO 的通用条件。

[撤销紧急状态的请求有何不同](private-call-emergency-cancel-request.md)；[撤销时的响应与告警条件](private-call-emergency-cancel-responses.md)；[Stage 1 要求了哪些私呼能力](emergency-private-call-state.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.5 请求步骤 1–5、注及各接收分支；§6.2.8.3.2、§6.2.8.3.4、§6.2.8.3.5。
