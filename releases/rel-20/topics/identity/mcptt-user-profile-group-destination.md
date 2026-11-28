# MCPTT 用户配置档：紧急组呼、紧迫险情组呼和组紧急告警的目的组

在 MCPTT 用户配置档里，紧急组呼、紧迫险情组呼和组紧急告警各有自己的 `entry-info`。三个条文都能指向当前选中的 MCPTT 组，也都为在网情况写了采用该条目 `uri-entry` 的条件。先找对业务条目，再判目的来源。

## 找到三种业务各自的条目

下表相对 `Common/MCPTT-group-call`。TS 24.484 V20.1.0 §8.3.2.7 按 `entry` 所在位置区分用途；TS 24.483 [4] 的 `Usage` 仅作引用定位。

| 业务 | `entry-info` 所在位置 | `Usage` 指向 |
| --- | --- | --- |
| 紧急组呼 | `EmergencyCall/MCPTTGroupInitiation/entry` | §5.2.34D |
| 紧迫险情组呼 | `ImminentPerilCall/MCPTTGroupInitiation/entry` | §5.2.39D |
| 组紧急告警 | `EmergencyAlert/entry`，没有 `MCPTTGroupInitiation` 中间层 | §5.2.43E |

## 当前选中组和条目 URI，何时用哪一个？

- **当前组｜各项 a)**：`UseCurrentlySelectedGroup` 指用户当前选中的 MCPTT 组。这三个 a) 本身没另写在网限定，不从省写推出离网后备规则。
- **条目 URI｜各项 b)，明写在网**：`DedicatedGroup` 取同一 `entry` 的 `uri-entry`，不以有没有当前选组为条件。若写的是 `UseCurrentlySelectedGroup`，在网且用户没有当前选组，才按 b) 取该 `uri-entry`。两个入口是“或”，不是要求同时满足。

例如两个在网紧急组呼档都写了同一条目 URI，而且用户当前已选 A 组：`UseCurrentlySelectedGroup` 指 A；`DedicatedGroup` 指条目 URI。若前者只在日志里没看到选中组，不等于已知用户没有当前选组。单见 URI、属性缺失或值不明，不能证明“已确认 `UseCurrentlySelectedGroup` 且没有当前选组”。若 b) 的条件已成立但 URI 没取到，仍无法从这份记录读出目的值。要查某次调用是否采用、已发或已收目的地址，须另找这次的证据。

## 提纲、Schema 和条文用途分开查

§8.3.2.1 在 `Common/MCPTT-group-call` 下为三种业务分别列零或一项，前两种经 `MCPTTGroupInitiation`，组紧急告警直达 `entry`。§8.3.2.3 的 `MCPTTGroupCallType` 则是 `0..unbounded` choice。它把 `EmergencyCallType` 声明为包含 choice 的序列，列有组发起、私呼收件人及扩展选项；`ImminentPerilCallType` 的序列声明组发起子项，`EmergencyAlertType` 的序列直接声明 `entry`。两种组发起共用的 `MCPTTGroupInitiationEntryType` 还有扩展选项，不能把其中的 `entry` 放进每个选项，也不能从局部出现次数判断整档或重复项会被接受。

对用 `EntryType` 声明的实际条目，`uri-entry` 是必需的 `xs:anyURI` 子元素。选当前组时按用途不取该 URI，不会取消结构要求。提纲写 `entry-info` 可选；Schema 的属性声明未写 `use`、`default` 或 `fixed`。§8.3.2.7 称其为 string；§8.3.2.3 用基于 `xs:normalizedString` 的 `EntryInfoTypeList`，列四个值：`UseCurrentlySelectedGroup`、`DedicatedGroup`、`UsePreConfigured`、`LocallyDetermined`。本页三个组条文只说明前两个。另两个值出现在共享类型里，不会给这些组条目补新用途；缺属性也不默认成其中一项。另如 `index`，提纲要求它，Schema 引用的 `IndexType` 声明 `xs:token`，未写 `use="required"`。

§8.3.2.6 的通用 Schema 约束仍适用，但没为这些 `entry-info` 条款另列具名 409。不要借用[用户档的其他 XCAP 校验](mcptt-user-profile-xcap-validation.md)或从本条推整档接纳。紧急私呼与私紧急告警各有自己的收件人语句，不套组的两个值；其中的 ProSe 字段另见[私呼对端与本机标识](mcptt-user-profile-prose-discovery-and-user-ids.md)。目的配置也不回答[用户归属名单](mcptt-user-profile-group-affiliation-lists.md)、[呼叫紧急状态和告警](../calls/emergency-private-call-state.md)或[服务配置时限](mcptt-emergency-call-service-timers.md)。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-group-destination.json)
