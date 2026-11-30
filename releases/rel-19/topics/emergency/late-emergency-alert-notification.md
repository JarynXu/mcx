# MCPTT 紧急告警补通知：新归属或恢复覆盖后 CF 何时发送？

Rel-19，TS 24.379 V19.4.0，Stage 3；在网控制 MCPTT 功能（CF）按 §12.1.3.4，为新归属或从失去覆盖恢复的客户端补发尚未结束的组紧急告警通知。

## 先看通知，再核同一个组的两项条件

CF 已收到某客户端**新归属**或**从失去覆盖恢复**的通知，两者满足其一。要向这个客户端补送告警，还要同时满足：该用户所归属的 MCPTT 组有未结紧急告警，且**有该告警的关联组没有正在进行的通话**。不能拿另一个组没有通话来满足第二项。收到恢复覆盖通知不等于该客户端重新发了告警；原文注把恢复覆盖的通知机制排除在本规范范围外。

[归属服务器流程](../groups/explicit-affiliation-server-state.md)里的 [§9.2.2.3.3 第 14 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=231)（印刷页 230）在存在未结告警时调用本条。该入口没有替代本条的无通话条件。第 15 项的重组通知不属于本条。

## 发给谁，正文写谁

CF 按 [§6.3.3.1.11](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=136) 生成 SIP MESSAGE，按 [§6.3.3.1.12](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=137) 补充告警正文（印刷页 135–136），再按 TS 24.229 发送。

| 位置 | 写入的标识 |
| --- | --- |
| SIP Request-URI | 通知目标用户所关联的终接参与 MCPTT 功能（T-PF）的公共服务身份（PSI）。 |
| 正文 `mcptt-request-uri` | 通知目标用户的 MCPTT ID。 |
| 正文 `mcptt-calling-group-id` | 存在这条未结告警的关联组 ID。 |
| 正文 `mcptt-calling-user-id` | **最初发起这条未结告警的用户**的 MCPTT ID；不因另一客户端新归属或恢复覆盖而改写。 |

这里的正文是 `application/vnd.3gpp.mcptt-info+xml`；第 1(b) 将原告警发起者写在 `mcpttinfo/mcptt-Params` 的 `mcptt-calling-user-id`。告警的 `alert-ind` 由 §6.3.3.1.12 置为 `true`。该 helper 只在实际收到携带位置正文的 SIP 请求时要求复制它。本条的触发是 CF 收到新归属或恢复覆盖通知，不能据此断言必须重发原位置或重新取位。不展开 PSI 发现或跨系统路由。

这是 CF 为特定客户端发送已有告警的通知。发送不证明客户端收到或显示；本条没有清除告警的步骤。用户[发起新的独立告警](standalone-group-alert.md)、终端[收到紧急告警区域通知](emergency-alert-area-notification.md)和[取消告警](standalone-alert-cancellation.md)是各自的入口。

依据：[TS 24.379 V19.4.0 §12.1.3.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=554)，印刷页 553–554。[结构化条件](late-emergency-alert-notification.json)。
