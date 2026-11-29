# MCData 在网用户档：按组的会话挂起时长与处置通知名单

MCData 在网用户档的 `OnNetwork/ConversationManagement` 有三件事：每个指定组关联的会话挂起时长，以及两份列出消息发送者之外的通知接收对象的名单。组时长不决定名单，名单也不表示一次通知已经发出。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。下列 TS 24.483 条号只定位本版引用的 MO 字段。

## 先看容器，再看局部条目

§10.3.2.1 第 9 项写 `OnNetwork` 为零或一个，第 9(g) 项写它可含一个 `ConversationManagement`。若配置这个块，提纲列至少一条 `MCDataGroupHangTime`，并分别列具名的 `DeliveredDisposition` 和 `ReadDisposition`；两份名单各可含零条或多条 `entry`。

§10.3.2.3 的根元素 choice 为 1..unbounded，`OnNetworkType` 的 choice 为 0..unbounded；两处都是整组次数，不能直接作各具名子项的次数。已定位到 `ConversationManagementType` 的局部块时，sequence 按序声明至少一条 `MCDataGroupHangTime`、一个 `DeliveredDisposition` 和一个 `ReadDisposition`，随后是可选扩展。两个名单都采用 `ListEntryType`，其 0..unbounded 是含 `entry` 与扩展选项的整组 choice 次数。名单无条目不等于可以省略具名名单，也不等于记录没读全时已经确认名单为空。

## 挂起时长属于该用户配置的该组

`OnNetwork/ConversationManagement/MCDataGroupHangTime` 下，§10.3.2.1 把 `MCData-Group-ID` 写为含一个 `entry`。§10.3.2.3 直接把 `MCData-Group-ID` 声明为 `EntryType`，其中 `uri-entry` 是具名必需的 `xs:anyURI`，`display-name` 可省；没有在组 ID 下另声明一个具名 `entry` 层。§10.3.2.7 在 `uri-entry` 和 `display-name` 两个段落分别描述所配组的 ID 和可读名称，两句都旁指 `Hang-Time`。组名不替代组 ID。对应 TS 24.483 §10.2.76（`MCDataGroupID`）、§10.2.77（`DisplayName`）。

提纲、Schema 和前述 ID／名称句拼作 `Hang-Time`，但 §10.3.2.7 单列这个值的句子印的是 `HangTime`。后一句描述该 MCData 用户与已配置 MCData 组关联的会话挂起时长，对应 TS 24.483 §10.2.78（`HangTime`）。局部声明的 `Hang-Time` 是具名必需的 `xs:duration`，无 `default` 或 `fixed`。保留两个表面的拼法，不认作可互换的元素名。没有从这一句得到默认值、计时起止、实际退出或存储规则。

[Common 的单次发送时长](mcdata-user-profile-tx-rx-control.md)和[在网业务档的 ad hoc 挂起计时](mcdata-on-network-adhoc-group-data-config.md)是别的项；业务档的[暂存等待与周期公告](mcdata-common-tx-rx-duration-config.md)也不是这里的组值。不要搬用它们的计时、格式或专用诊断。§10.3.2.6 要求用户档符合 Schema，未为这里的名字另列专用 409；[XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)另查具名分支。

## 两份附加收件名单：ReadDisposition 的 ID 与名称原句不一致

两个名单分别是 `OnNetwork/ConversationManagement/DeliveredDisposition` 与 `OnNetwork/ConversationManagement/ReadDisposition`。每个名单的 `entry` 用 `EntryType`，内含具名必需的 `xs:anyURI` `uri-entry` 和可省的 `display-name`；这里的 ID 是用户标识，不是组 ID 或显示名。

| 名单 | §10.3.2.7 的 ID 句 | §10.3.2.7 的名称句 |
| --- | --- | --- |
| `DeliveredDisposition` | `uri-entry` 段写消息送达处置通知；TS 24.483 §10.2.82（`MCDataID`） | `display-name` 段也写消息送达处置通知；§10.2.83（`DisplayName`） |
| `ReadDisposition` | `uri-entry` 段原印 “message delivered disposition notification”；§10.2.87（`MCDataID`） | `display-name` 段原印 “message read disposition notification”；§10.2.88（`DisplayName`） |

四句都说名单指向的接收对象在消息发送者之外，没说用名单替换发送者。保留 `ReadDisposition` 两句对通知类型的分歧：不把 ID 句校成 read，不把两个名单合并，也不把 ID、名称当成两个独立动作。字段名、名称或名单存在都不能证明实际送达、已读、通知已发、通知已到、具体发送触发、去重或某次通信适用范围。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-conversation-management.json)
