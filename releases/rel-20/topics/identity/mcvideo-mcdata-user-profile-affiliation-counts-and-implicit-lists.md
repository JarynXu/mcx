# MCVideo 与 MCData 在网用户档：归属组数上限与隐式归属名单

读一个用户的在网档，`MaxAffiliationsN2` 回答这个用户最多获准归属多少个本业务的组；`ImplicitAffiliations` 列这个用户隐式归属哪些组。不能从名单条数算出上限，也不能从上限确定任一具体组是否在名单中或是否已归属。MCVideo 和 MCData 各读各的档。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。TS 24.483 条号仅定位本版引用的 MO 项。

## 先找在网档里的两个同级项

| 读哪处 | 两个业务各自的声明 |
| --- | --- |
| 提纲，§9.3.2.1 和 §10.3.2.1 第 9 项 | `OnNetwork` 为零或一个。有此块时，9(c) 要求一个 `MaxAffiliationsN2`；9(d) 写可有 `ImplicitAffiliations`，名单含一个或多个 `entry`。 |
| Schema，§9.3.2.3 和 §10.3.2.3 | 根 choice 的整组次数为 1..unbounded，`OnNetworkType` 的整组 choice 为 0..unbounded。两个字段是同级具名子项，不在 `anyExt` 或组条目里面。整组次数不能当成某个具名字段的独立次数。 |
| 名单与条目的局部 Schema | `ListEntryType` 的整组 choice 为 0..unbounded，包含 `entry` 和扩展选项；与提纲所写条目 1+ 分开。`entry` 用 `EntryType`，其 `uri-entry` 为必需的 `xs:anyURI`，`display-name` 可省。 |

两处计数都声明为 `xs:nonNegativeInteger`，该声明没有 `default`、`fixed` 或局部最大值约束。数字 0 在这个类型的值域内，负数不在。不能把已知的 0 当成缺项、默认值或功能关闭，也不能据局部类型判定整档被接纳。对名单也要区分确认缺项、确认零条目和未读全配置。

## 数字给上限；条目分别给组 ID 和可读名称

| 在网用户档 | `OnNetwork/MaxAffiliationsN2` | `OnNetwork/ImplicitAffiliations/entry` |
| --- | --- | --- |
| MCVideo，§9.3.2.7 | 该用户获准归属的 MCVideo 组数上限。所引 MO 名原印 `MaxAffiliationsNc2`，TS 24.483 §13.2.67。 | `uri-entry` 是该用户隐式归属的 MCVideo 组 ID，§13.2.55（`MCVideoGroupID`）；`display-name` 是组的可读名称，§13.2.56（`DisplayName`）。 |
| MCData，§10.3.2.7 | 该用户获准归属的 MCData 组数上限。所引 MO 名原印 `MaxAffiliationsN2`，TS 24.483 §10.2.71。 | `uri-entry` 是该用户隐式归属的 MCData 组 ID，§10.2.59（`MCDataGroupID`）；`display-name` 是组的可读名称，§10.2.60（`DisplayName`）。 |

两条计数语义句没有重写父项，位置由各自的提纲和声明定位。MCVideo 用户档元素仍是 `MaxAffiliationsN2`；`MaxAffiliationsNc2` 是 §9.3.2.7 所印的外引名，不是另一个用户档元素。MCData 引用原写不同，不合并或订正。

名单里的名称不代替组 ID。不能从一条名单记录证明实际归属已经发生，也不能用它补授权上限，或把它和 `MCVideoGroupInfo`、`MCDataGroupInfo` 当成已建立的子集关系。要回答某次归属，须另有同一业务、同一用户、目标组及相应运行证据。配置值不提供剩余配额、计数算法或服务器的实际决定。

## 校验与相邻条目

§9.3.2.6 和 §10.3.2.6 有通用 Schema 要求，没有为这里两个字段单列专用 409 或缺项回退。不能借优先级、ProSe 标识或预选冲突的诊断，也不能由此预测本次 XDMS 响应。[用户档的 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)另查。

本页的 N2 不数视频流、并发组呼或别名动作。[MCPTT 的 N2、N6、N7](mcptt-user-profile-count-limits.md)和[MCPTT 两份组名单](mcptt-user-profile-group-affiliation-lists.md)是其他业务条款。[在网组的归属/取消规则](mcvideo-mcdata-user-profile-affiliation-rules.md)另查条件与触发；[MCData 的状态获取和远程改选组](mcdata-user-profile-presence-and-remote-group-change.md)列目标用户，不列隐式归属的组。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-affiliation-counts-and-implicit-lists.json)
