# 离网 MCPTT 组呼：呼叫类型状态机 T 记录什么？

**基本控制 S 与类型控制 T 并行。** T0 是等待建立的初始状态，T1–T3 区分本端正在参加的组呼类型。查[基本控制怎么处理事件](offnetwork-group-basic-unhandled-events.md)时，不把 T0–T3 当成 S 的状态。

| T 状态 | 本端含义 |
| --- | --- |
| T0 | 等待呼叫建立；是类型状态机的初始状态。 |
| T1 | 本端 UE 参加正在进行的紧急组呼。 |
| T2 | 本端 UE 参加正在进行的普通组呼。 |
| T3 | 本端 UE 参加正在进行的迫近危险组呼。 |

类型状态机关联四项保存信息：**当前呼叫类型、当前 ProSe 每包优先级、本通呼叫最后改变类型的时间和用户**。发送消息时，MCPTT 客户端向下层指示 T 关联的已保存当前 ProSe 每包优先级。该值按 TS 24.483 描述；本条不说明下层最终怎样使用。

图 10.2.3.2-1 是状态与转换的概览。要查触发条件或动作，看对应过程：[类型记录清理与无处理规则事件](offnetwork-group-type-release-and-unhandled-events.md)、[隐式降级](offnetwork-group-implicit-downgrade.md)、[显式紧急降级](offnetwork-group-emergency-explicit-downgrade.md)、[显式迫近危险降级](offnetwork-group-imminent-peril-explicit-downgrade.md)。这些状态只表示本端状态，不能证明整组状态、实际话权或下层处理结果。

依据：TS 24.379 V19.4.0 [§10.2.3.1–.2 开头，印刷页 394](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=395)、[图 10.2.3.2-1、记录和 T0，印刷页 395](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=396)、[§10.2.3.3.2–.4，印刷页 396](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=397)。[结构化记录](offnetwork-group-call-type-control.json)

[用户发起探测时选呼叫类型](offnetwork-group-type-selection-on-user-probe.md)是 T0 的一个过程；这里选了类型仍留在 T0。
