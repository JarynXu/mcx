# 离网 MCPTT 组呼：用户发起探测时，T0 怎样选呼叫类型？

本端**类型控制在 T0**，收到 MCPTT 用户为某一组发起呼叫探测的指示。这里判断要保存哪种呼叫类型，不判断这通呼叫是否已经建立。

| §10.2.3.4.2 步骤 | 条件 | 本端处理 |
| --- | --- | --- |
| 1 | 保存的紧急告警状态为真，且组配置 `/<x>/<x>/Common/AllowedEmergencyCall` 为真。 | 客户端须保存当前呼叫类型为紧急组呼，并保存该离网类型对应的 ProSe 每包优先级。 |
| 2(a) | 保存的紧急告警状态为假，用户发起紧急呼叫，且用户档案 `/<x>/<x>/Common/MCPTTGroupCall/EmergencyCall/Enabled`、组配置 `/<x>/<x>/Common/AllowedEmergencyCall` 均为真。 | 客户端须保存当前呼叫类型为紧急组呼，并保存该离网类型对应的 ProSe 每包优先级。 |
| 2(b) | 保存的紧急告警状态为假，用户发起迫近危险组呼，且用户档案 `/<x>/<x>/Common/MCPTTGroupCall/ImminentPerilCall/Authorised`、组配置 `/<x>/<x>/Common/AllowedImminentPerilCall` 均为真。 | 客户端须保存当前呼叫类型为迫近危险组呼，并保存该离网类型对应的 ProSe 每包优先级。 |
| 2(c) | 保存的紧急告警状态为假，用户发起的组呼既不是紧急呼叫，也不是迫近危险组呼。 | 客户端须保存当前呼叫类型为普通组呼，并保存该离网类型对应的 ProSe 每包优先级。 |

表中的紧急状态指 §12.2.2.2 告警状态机所关联的已保存状态；优先级类别只按本段对 TS 24.483 的引用读取。步骤 2(b) 的原文在两项配置之间缺连接词，组配置叶名末尾也印有空格；两项仍分别核对，不把空格当作另一个叶名。

步骤 3–5 不另加选型前提：客户端须把当前 UTC 存为最后类型变更时间，把自己的 MCPTT 用户 ID 存为最后类型变更用户，并留在 T0。

只写本端 T 的记录。未满足某条特殊呼叫前提不等于自动选普通呼叫；未规定配置缺失后的默认、优先级数值、探测是否已发送、基本控制 S 转移或呼叫已建立。 [基本控制的探测和建呼](offnetwork-group-probe-and-start.md)和[类型状态机 T0–T3](offnetwork-group-call-type-control.md)另查。

依据：TS 24.379 V19.4.0 [§10.2.3.4.2，印刷页 396](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=397)及[续页 397](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=398)。[结构化记录](offnetwork-group-type-selection-on-user-probe.json)

收到探测回复后，读[公告类型与 T 状态切换](./offnetwork-group-probe-response-type-control.md)。该条所列分支命中时，两项变更记录取自公告，不是本端初始值。
