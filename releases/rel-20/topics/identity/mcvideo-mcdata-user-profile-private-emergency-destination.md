# MCVideo 与 MCData 用户档：紧急私呼、私告警与一对一通信目的

`LocallyDetermined` 下确知没有选中用户时，改取配置 URI 是两条**在网私告警**的规则。MCVideo 紧急私呼的同名值没有这条后备；MCData 紧急一对一通信接收方条文只说明目的用途，没列选择值。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。以下 TS 24.483 条号只供定位。

## MCVideo 紧急私呼取哪个目的？

§9.3.2.1/.3 把接收方放在 `Common/PrivateCall/EmergencyCall/MCVideoPrivateRecipient`。§9.3.2.7 的 Usage 原写 `PrivateCall/EmergencyCall/MCVideoPrivateRecipient/entry`，没写 `Common`。查这里的 `entry-info` 时，区别同一接收方的 `entry` 和 `ProSeUserID-entry`：

| 条件 | 本条使用的目的 |
| --- | --- |
| `LocallyDetermined` | 用户选中的 MCVideo 用户 ID。a) 本身不另写模式。 |
| `UsePreConfigured`，在网紧急私呼 | 同一接收方 `entry/uri-entry` 的值。 |
| `UsePreConfigured`，离网紧急私呼 | 同一接收方 `ProSeUserID-entry/User-Info-ID` 的值，不是 `DiscoveryGroupID` 或本机 ID。 |

已知没选人也不能把告警的后备加到私呼；本条没有这一步。§.7 分别给 URI、显示名和 Usage 指向 §13.2.38T、§13.2.38W、§13.2.38X。显示名不是地址。

## 两业务的在网私告警何时改取配置 URI？

| 选择条件 | MCVideo 在网私紧急告警 | MCData 在网一对一紧急告警 |
| --- | --- | --- |
| `LocallyDetermined`，有选中用户 | 选中的 MCVideo ID | 选中的 MCData ID |
| `UsePreConfigured` | 本告警的 `entry/uri-entry` | 本告警的 `entry/uri-entry` |
| `LocallyDetermined`，确知当前未选中用户 | 本告警的 `entry/uri-entry` | 本告警的 `entry/uri-entry` |

`UsePreConfigured` 分支不以有无当前选中用户为条件；两条后备只覆盖 `LocallyDetermined` 且确知无选中的情况，片段未见、状态未知都不算。应用到一次实例时还须能确定本条所需的字段值；规范用法不证明某次发送或接收。

- **MCVideo §9.3.2.7** 的 Usage 直接写 `PrivateEmergencyAlert/entry`；URI 和显示名两句却印 `PrivateEmergencyAlert/EmergencyAlert/entry`。多出的 `EmergencyAlert` 只保留为这两句原写，不补给 Usage 或 §.1/.3。URI、显示名、Usage 分别指向 TS 24.483 §13.2.87G、§13.2.87H、§13.2.87I。
- **MCData §10.3.2.7** 的 URI、显示名与 Usage 都指 `OnNetwork/One-To-One-EmergencyAlert/entry`，不多一层 `EmergencyAlert`，分别指向 TS 24.483 §10.2.91、§10.2.92、§10.2.93。

## MCData 紧急一对一通信：接收方用途不等于告警选择器

§10.3.2.7 另有 `EmergencyCall/MCDataPrivateRecipient/entry`，说的是紧急一对一通信的接收方地址。原句给两个语境：`Common/One-to-One-Communication`，或 `OnNetwork/anyExt/IncomingOne-to-OneCommunicationList`。Common 一侧未另写模式。该句没有为此接收方列 `LocallyDetermined`、`UsePreConfigured`、无选中后备，也没有说明此处按条件从 `uri-entry` 或 `ProSeUserID-entry/User-Info-ID` 取值。

§.1 的 Common 提纲在一对一配置的可选 `anyExt` 中列可选 `EmergencyCall`，其中列零或一 `MCDataPrivateRecipient`，含 `entry`；在网入向名单提纲列的是 ID/KMS 项。§.3 的 Common 容器和入向全局名单名重用 `One-to-One-CommunicationType`，它有可选 `anyExt`；`EmergencyCall` 是单独的全局声明，并非该类型的具名直接子项。该紧急类型的序列含 `MCDataPrivateRecipient`，已有的私接收方类型内声明必需的 `entry` 和 `ProSeUserID-entry`。不能用 §.7 的用途句补一条可用 XML 路径，也不能用类型的两个孩子补一套目的选择规则。

## 结构、枚举和实况分开看

§9.3.2.1 与 §10.3.2.1 都写 `OnNetwork` 0 或 1 块，模式块内各列一个自己的在网私告警；各 §.3 的 0..unbounded 是 `OnNetworkType` 的整组 choice，告警所用的 `EmergencyAlertType` 内是直属 `entry`。MCVideo 普通 Common 私呼配置内的紧急块是另一处：§9.3.2.1 列一个 `EmergencyCall`，§9.3.2.3 在 `MCVideoPrivateCallType` 声明它 `minOccurs=0`，不据任一局部说整份档可接纳。

两业务各自的 `EntryType` 里，`uri-entry` 是具名必需的 `xs:anyURI`，`display-name` 可省；`entry-info` 是可选属性，没有在此声明 `default` 或 `fixed`。各自 `EntryInfoTypeList` 对 `xs:normalizedString` 枚举 `UseCurrentlySelectedGroup`、`DedicatedGroup`、`UsePreConfigured`、`LocallyDetermined`。类型枚举不等于每个私条目都有四种用途；前两个组值、缺失属性、未确认所填值都不能冒充本页私用条件。各 §.6 仍要求整档符合 Schema，没有为 `entry-info` 单列专门响应；不套旧身份、文件或八位组的 409。

查规范不需要先有抓包。要判断一次观察，须分清业务、条目、涉及的模式、属性值、是否已知选了人以及目标值；配置本身不证明实际授权、发送、接收或终端处理。

[MCVideo 与 MCData 的 ProSe 标识](mcvideo-mcdata-user-profile-prose-ids.md)负责组、对端、本机身份与八位组校验。[MCPTT 私呼和私告警](mcptt-user-profile-private-emergency-destination.md)及[MCPTT 组目的](mcptt-user-profile-group-destination.md)查各自场景，不能移用。[用户档 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)另查根身份、文件名和预选。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-private-emergency-destination.json)
