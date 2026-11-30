# 进出 MCPTT 紧急告警区域：何时发告警，离开会不会清状态

Rel-19，TS 24.379 V19.4.0，Stage 3；在网 MCPTT 客户端实际收到 §12.1.1.6 命名的紧急告警区域进出 SIP MESSAGE 通知。

第 1 项检查收到的 MESSAGE 是否含 `application/vnd.3gpp.mcptt-info+xml` 正文，且其中 `emergency-alert-area-ind` 为明确的 `true` 或 `false`。

- **`true`（进入）：**客户端可向用户提示本端已进入预定义紧急告警区域。只有该 MCPTT 用户不处于 `emergency state` 时，客户端才必须启动 §12.1.1.1 的紧急告警发起流程。用户已处于紧急状态不影响可选提示。
- **`false`（退出）：**客户端可向用户提示本端已退出。注说明已设置的 MCPTT 紧急状态保持；需要时用户可手动清除。退出不自动清除紧急状态，也不启动取消告警或取消组紧急状态的流程。

**对本通知的回执另算。**第 2、3 项要求客户端按 TS 24.229 生成 SIP 200 (OK) 并发向 MCPTT 服务器，列在第 1 项的正文和值判断之外。这个 200 既不以发起告警或显示提示为条件，也不是另起的告警请求的应答。缺少触发正文或没有明确的区域标记值时，不能据第 1 项推出发起、显示或状态变化。不要将任意或格式错误的 MESSAGE 当作本条命名的通知。

需要继续看 §12.1.1.1 时，可查 [DedicatedGroup 独立组告警](standalone-group-alert.md)的有限流程。其目标组、许可与收件条件只适用于该页范围，不是区域通知的入口条件。

用户手动清除自身紧急状态，不等于取消告警或取消组状态。[独立告警取消](standalone-alert-cancellation.md)见 §12.1.1.2；[§12.1.1.5（印刷页 542）](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=543)则从用户要求取消无进行中通话的预安排组的 in-progress emergency 状态开始，不是收到区域退出通知。[有通话时取消组状态](group-inprogress-cancel.md)与 §12.1.1.5 也不是同一路径。若通知标记为 `group-geo-area-ind`，查[组地理区域与归属](../groups/group-geographic-area-notification.md)。

依据：[TS 24.379 V19.4.0 §12.1.1.6 第 1–3 项及注](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=545)，印刷页 544。[结构化条件](emergency-alert-area-notification.json)。
