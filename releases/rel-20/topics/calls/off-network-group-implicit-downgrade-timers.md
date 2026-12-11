# 离网组呼隐式降级时，TFG13、TFG14 从什么时候算？

**从消息记录的上次呼叫类型变更时间算，不是从本机现在收到消息时重新给一个完整时限。** MCPTT 客户端须把定时器设为 `X − (Y − Z)` 秒。X 是组配置给定的时限；Y 是当前 UTC 时间，以 1970 年 1 月 1 日 UTC 零时为起点计秒，不计闰秒。Z 取下表所列消息里的 `Last call type change time` 信息元素。

| 计算哪个定时器 | X：组配置中的参数（TS 24.483） | Z：从哪种消息取时间 |
|---|---|---|
| TFG13：紧急组呼隐式降级 | `/<x>/<x>/OffNetwork/EmergencyCallCancel` | `GROUP CALL ANNOUNCEMENT` 或 `GROUP CALL EMERGENCY END` |
| TFG14：紧迫险情组呼（imminent peril group call）隐式降级 | `/<x>/<x>/OffNetwork/ImminentPerilCallCancel` | `GROUP CALL ANNOUNCEMENT` 或 `GROUP CALL IMMINENT PERIL END` |

例如，假设 X 是 60 秒，上次变更距现在 20 秒，结果就是 40 秒。这个 60 只是示例，不是标准默认值。两条计算规则没有说明结果为负时如何处理。公式外形与[基本呼叫最长时限定时器 TFG6](off-network-group-announcement-and-duration-timers.md)相同，计时起点不同：TFG6 看呼叫开始时间，TFG13、TFG14 看呼叫类型变更时间。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.2.3.4.1.1（TFG13）及 §10.2.3.4.1.2（TFG14）。
