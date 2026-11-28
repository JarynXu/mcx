# MCPTT 用户配置档：自动归属、自动取消归属与手动限制

地理区域变化或功能别名激活状态变化，**任一项就能触发在网 MCPTT 客户端评估规则**。§8.3.2.7 另写触发条件：当**同一条规则**内有至少一个位置条件和至少一个功能别名条件满足，客户端按对应规则触发归属或取消归属。不能从甲规则取满足的位置条件，再用乙规则的别名条件凑成一次触发。

依据：3GPP TS 24.484 V20.1.0（Release 20，Stage 3）§8.3.2.1/.3/.7。§8.3.2.6 用来核通用校验边界。TS 24.483 [4]、TS 23.032 [31] 的条款只作引用定位。

## 评估何时发起，哪类规则触发哪种动作？

§8.3.2.7 把 `RulesForAffiliation` 和 `RulesForDeaffiliation` 分别放在 `OnNetwork/MCPTTGroupInfo/entry/anyExt`。两者的评估入口都是地理区域变化**或**功能别名激活状态变化；别名列表说触发评估可来自激活或停用，不只激活。前者有符合条件的规则时，客户端触发该组的归属（TS 24.483 §5.2.48B4A）；后者有符合条件的规则时，客户端触发该组的取消归属（§5.2.48B4B）。

例如进入规则所指区域，可触发评估；若只满足这条的位置条件，没有证据确认这条的别名条件也满足，不能判这条已触发归属。反过来，别名状态变化也不替代位置条件。条文说类别内是“任一满足”，不必每个位置项、每个别名项都满足。两个规则列表不互为反转；条文未给两边同时满足时的先后或胜出规则。找到配置、符合条文条件或看到触发，都不能据此说服务已经完成状态变更，也不确认已加入通话。

## 位置列表的“一个”和“可选”分别写在哪？

| 位置 | `RulesForAffiliation` | `RulesForDeaffiliation` |
| --- | --- | --- |
| §8.3.2.1 提纲：位置列表 | 一个 `ListOfLocationCriteria` | 零或一个 `ListOfLocationCriteria` |
| §8.3.2.1 提纲：别名列表 | 零或一个 `ListOfActiveFunctionalAliasCriteria`；列出时至少一个 `entry` | 同左 |
| §8.3.2.7 用途 | 把位置列表、进入区域和退出区域写为可选；别名列表的说明写一或多个 `entry` | 也把位置列表写为可选；别名列表的说明同样写一或多个 `entry` |

提纲中，若有位置列表，两种规则都写进入项、退出项各一或多个；每项列多边形或椭圆弧，另可含速度、航向扩展。Schema 里，两种规则在 §8.3.2.3 各有全局声明，共用 `RulesForAffiliationManagementType`：`0..unbounded` choice 列两种名单及扩展。其 `GeographicalAreaChangeType` 的进入项、退出项各自为 `0..unbounded`；别名名单的 `ListEntryType` 本身也是 `0..unbounded` choice。不要把这几种出现次数写成一致，也不从可选或空名单推出条件自动为真、自动为假，或整个档一定能被接纳。§8.3.2.6 仍要求通用 Schema，未给这两种规则或手动标志另列具名 409。

进入与退出指区域变化，不只是记录里有位置或落在区域内。别名列表指所列功能别名的状态变化，不只是出现别名或 ID。归属段用 `GeographicalAreaType`，另指 TS 23.032 [31] §5.2 的多边形和 §5.7 的椭圆弧；该进入项的可选扩展列 `MinimumSpeed/MaximumSpeed` 与 `MinimumHeading/MaximumHeading`（均描述为 unsignedShort），退出项指相同子项。不由字段、坐标或安静日志推断是否跨界、实际测得值、取样算法，或应该把另一个业务的规则搬来。

## 什么时候不许手动取消归属？

当 `manual-deaffiliation-not-allowed-if-affiliation-rules-are-met` 为 `true` **且该组的归属规则满足**时，§8.3.2.7 说用户不允许取消该组归属。限定的是手动动作；不改 `RulesForDeaffiliation` 的自动触发条件，也不等于已经拒绝了某次请求。只见 `true`、只见自动取消规则满足、条件未知、标志为 `false` 或未见标志，都不足以据此证明手动可用或已拒绝。Schema 的全局 `xs:boolean` 声明没有 default 或 fixed。

§8.3.2.1 把手动标志列为可选 `entry/anyExt` 所可含的一项。§8.3.2.7 的手动标志句按外到内写 `OnNetwork/anyExt/MCPTTGroupInfo/anyExt`，没有写 `entry`；它和两种自动规则的父链也不同。保留原印层级差异，不造第二条已支持的 XML 路径。该句只指 TS 24.483 [4] §5.2.48B6。邻近的功能别名手动停用标志另管别名，不是这个组脱离限制。

[在网组名单](mcptt-user-profile-group-affiliation-lists.md)区分隐式归属和获准归属；[归属数量](mcptt-user-profile-count-limits.md)、[组服务器 URI](mcptt-user-profile-group-server-info.md)和[用户档 XCAP 校验](mcptt-user-profile-xcap-validation.md)回答另外的问题。它们不能替代这里的触发和证据条件。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-affiliation-rules.json)
