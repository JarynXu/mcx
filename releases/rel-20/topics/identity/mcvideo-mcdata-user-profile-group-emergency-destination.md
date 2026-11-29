# MCVideo 与 MCData 用户档：紧急组业务的六类目的选择

先分紧急组呼或通信、紧迫险情组呼或通信、组紧急告警。它们各有配置条目。MCData 前两条的主句说通信，b) 却印着在网组紧急告警；这是原文差别，不能把 b) 改成通信的运行规则，也不能合并到第三条告警。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。TS 24.483 和 RFC 只留本版指向。

## MCVideo：都在 Common 下，不都叫 EmergencyAlert

| 业务 | §9.3.2.1／.3 所指结构 | §9.3.2.7 的 Usage 路径原写 | URI／显示名／Usage 对应 TS 24.483 |
| --- | --- | --- | --- |
| 紧急组呼 | `Common/MCVideo-group-call/EmergencyCall/MCVideoGroupInitiation/entry` | `MCVideo-group-call/EmergencyCall/MCVideoGroupInitiation/entry` | §13.2.38D3／§13.2.38D4／§13.2.38D5 |
| 紧迫险情组呼 | `Common/MCVideo-group-call/ImminentPerilCall/MCVideoGroupInitiation/entry` | `MCVideo-group-call/ImminentPerilCall/MCVideoGroupInitiation/entry` | §13.2.38G3／§13.2.38G4／§13.2.38G5 |
| 组紧急告警 | `Common/MCVideo-group-call/EmergencyAlert/entry` | `EmergencyAlert/entry` | §13.2.38A5／§13.2.38A6／§13.2.38A7 |

前两条 Usage 没写 `Common`，第三条只写 `EmergencyAlert/entry`；告警的 URI 和显示名两句仍明写所在的 `MCVideo-group-call`。不搬入私告警的 `PrivateEmergencyAlert` 或其 URI／名称句的额外层。

三条 a) 都写 `UseCurrentlySelectedGroup` 时取当前已选 MCVideo 组，a) 并未另列模式。紧急和紧迫险情组呼的 a) 行尾原印 `; or`，组紧急告警的 a) 行尾只印 `;`。各自 b) 明写在网，其业务分别是紧急组呼、紧迫险情呼叫、组紧急告警。b) 取**本条目**的 `entry/uri-entry`：属性为 `DedicatedGroup` 不看有无选组；属性为 `UseCurrentlySelectedGroup` 时，这一配置 URI 分支还须确定当前没有选组。片段里看不到当前组不等于确知无选组。a) 不另列模式不等于证明离网行为。

§.1 在 Common 的 `MCVideo-group-call` 下分别列上述三个条目各一。§.3 的 0..unbounded 是 `MCVideoGroupCallType` 整组 choice 的次数；在 `EmergencyCallType` 中，组发起项和私接收方是不同的 choice 备选。两者不是同一条目，也不能用这些局部声明判整份档有效。

## MCData：前两条的 b) 都原印「在网组紧急告警」

§10.3.2.1 在 `ruleset/rule/actions/anyExt` 中列可含的 `MCData-group-call`，不在 Video 的 Common 位置。§10.3.2.3 将 `MCData-group-call` 全局声明为 `MCDataGroupCallType`，其整组 choice 为 0..unbounded，列 `EmergencyCall`、`ImminentPerilCall` 和 `EmergencyAlert` 等项；不是上述任一独立元素的次数。紧急型再以 sequence 声明组发起项和私接收方，不沿用 Video 的 choice。另一方面，§.1/.3 的 `Common/GroupEmergencyAlert` 是具名项，不是 `MCData-group-call/EmergencyAlert`，也不借 Common 一对一配置的可选紧急扩展。

| §10.3.2.7 主句写的目的 | 用途原写的条目 | b) 原写 |
| --- | --- | --- |
| 紧急组通信 | `MCData-group-call/EmergencyCall/MCDataGroupInitiation/entry` | `for an on-network group emergency alert` |
| 紧迫险情组通信 | `MCData-group-call/ImminentPerilCall/MCDataGroupInitiation/entry` | `for an on-network group emergency alert` |
| 组紧急告警 | `Common/GroupEmergencyAlert/entry` | `for an on-network group emergency alert` |

三条 a) 都写 `UseCurrentlySelectedGroup` 时的当前已选 MCData 组，未另列模式，句尾均原印 `and`。各 b) 内则是 `DedicatedGroup`，**或** `UseCurrentlySelectedGroup` 且确知当前未选组；取各自所指 `entry/uri-entry`。这里的 `DedicatedGroup` 不以已选、无选中或选组状态未知为条件，仍要保留 b) 自己的在网字样。保留 a) 行末的 `and`，不把它改成 `or`，也不把不同属性或选组状态叠为一次必须同时满足的条件。

前两条 b) 的字样不改成其主句对应的通信，不据此断定实际紧急或险情组通信的地址，也不并入第三个告警条目。本段只核文本差异，不判哪处该修。真正的组紧急告警按 `Common/GroupEmergencyAlert/entry` 读；它的 URI、名称、Usage 分别指向 TS 24.483 §10.2.38、§10.2.39、§10.2.40，前两条用途句没有列这类指向。

## 查字段与判断现场是两件事

两份 §.3 都把 `uri-entry` 声明为各自 `EntryType` 中具名必需的 `xs:anyURI`，`display-name` 可省，`entry-info` 是可选属性，无 `default` 或 `fixed`。各 `EntryInfoTypeList` 以 `xs:normalizedString` 枚举 `UseCurrentlySelectedGroup`、`DedicatedGroup`、`UsePreConfigured`、`LocallyDetermined`。后两值是类型允许的字面，不因此用于本页六条组用途。缺属性或不知其值不等于任何默认；各 §.6 仍有整档符合 Schema 的要求，不为 `entry-info` 单列专门 409。

查规范不需要抓包。读一次现场记录，须区分业务和条目、该分支所需模式、属性、当前组证据及地址值是否可确认。这里说明配置里的目的如何读，不证明实际发起、许可、投递、优先级或抢占。

[MCVideo 与 MCData 的私用目的](mcvideo-mcdata-user-profile-private-emergency-destination.md)另查私呼、私告警和紧急一对一接收方。[MCPTT 组目的](mcptt-user-profile-group-destination.md)是不同业务。[组呈现优先级](mcvideo-mcdata-user-profile-group-presentation-priority.md)与[用户档 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)不提供本页选择分支。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-group-emergency-destination.json)
