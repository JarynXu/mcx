# MCVideo 与 MCData 用户档：同模式组的呈现优先级

用户档里的 `RelativePresentationPriority` 是**组的呈现优先级**。在网组与其他在网组和在网用户相比，离网组与其他离网组和离网用户相比。MCVideo 与 MCData 都把组字段值限定在 0～255；两份 Schema 对整数 256 的局部判定却不同。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。MCVideo §9.3.2，MCData §10.3.2。

## 到哪一层找字段？

先选业务和模式，再找该模式内的组。字段是组的直接子元素，与组 ID 和服务器地址元素同级；不在这些地址元素里，也没有中间的 `entry` 或 `anyExt`。

| 业务 | 在网组的路径 | 离网组的路径 |
| --- | --- | --- |
| MCVideo | `OnNetwork/MCVideoGroupInfo/RelativePresentationPriority` | `OffNetwork/MCVideoGroupInfo/RelativePresentationPriority` |
| MCData | `OnNetwork/MCDataGroupInfo/RelativePresentationPriority` | `OffNetwork/MCDataGroupInfo/RelativePresentationPriority` |

两业务的 §.1 各自列在网、离网模式块 0 或 1 个；该块出现时列一或多组。在网组写可含此字段，离网组的子项 iv) 原列 **one**。各 §.3 的两个模式类型各自是 0..unbounded 的 `choice`，其中的组项引用同一个本业务组类型；组内字段在该类型中为 `minOccurs="0"`，没有声明 `default` 或 `fixed`。这两处分别回答结构提纲和局部 Schema 怎样写。局部可选不消除离网提纲的 one，也不给缺项赋值或给整份档作校验结论。

## 0～255 既是 Schema 的限制，也是 XDMS 校验吗？

| 业务 | §.3 对组字段的声明 | 已明确为整数 256 时 |
| --- | --- | --- |
| MCVideo | `mcvideoup:PriorityType` 以 `xs:nonNegativeInteger` 为基础，`minInclusive=0`、`maxInclusive=255`。 | 不满足该局部类型，也超出 §9.3.2.6 范围。 |
| MCData | 直接声明 `xs:nonNegativeInteger`，该处没有额外上界。 | 满足该局部数值类型，仍超出 §10.3.2.6 范围。 |

0 和 255 均在区间内，负数不满足非负整数类型。§.6 开头保留整档符合 Schema 的要求。其后每个业务各有一条组字段 0～255 校验，原句没有按模式分别列条。组字段的值超出该范围时，XDMS 须返回 HTTP 409 Conflict 并含 XCAP `constraint-failure`；若含 `phrase`，建议写 `Priority value out of range`。单看 409、建议文字、截取不全、已知缺项或坏格式，不能确认这一超范围分支。条款也不据此确定多个问题的检查顺序或某次实际返回。

## 这个数与呼叫的 Priority 有什么关系？

§9.3.2.7 和 §10.3.2.7 各自按在网、离网说明组的相对呈现。本版列去 TS 24.483 的 `RelativePresentationPriority` 分别为 MCVideo §13.2.51、§13.2.101 和 MCData §10.2.55、§10.2.111；这里只保留指向。它不把在网和离网或两个业务混排，不为对照的用户另添同名配置，也不能用来判定数越大越先呈现、实际呈现次序、话权或抢占。

另有组呼配置的 `Priority`：MCVideo §9.3.2.3 的 `Common/MCVideo-group-call/Priority` 使用同一个 `mcvideoup:PriorityType`，MCData §10.3.2.3 全局声明的 `MCData-group-call` 所用类型把 `Priority` 声明为 `xs:unsignedShort`。字段不同；即便 Video 共用类型，也不能把本页的具名校验或呈现语义搬到组呼字段。

[MCPTT 用户档优先级](mcptt-user-profile-priorities.md)另有组条目的扩展路径和用户呼叫字段。[MCVideo 与 MCData 的组服务器 URI](mcvideo-mcdata-user-profile-group-server-info.md)查同组的地址和回退。[用户档 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)查其他 409 分支；[Resource-Priority](mcvideo-mcdata-resource-priority-config.md)查业务配置和填头。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-group-presentation-priority.json)
