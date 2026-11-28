# MCVideo 与 MCData 用户档：ProSe 组标识、对端与本机标识

先确定字段指的是发现用的组、通信对端，还是本机 UE。MCVideo 的两条 `User-Info-ID` 用途都指私呼对端，MCData 则把一对一通信的接收方与离网本机分开。取值校验也按业务分：MCVideo 有一条具名的 6 八位组校验，MCData 有 3、3、6 三条。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。下文只把 TS 24.483、ProSe 相关规范和 RFC 4825 作为本版指向。

## MCVideo 私呼：同一类型用在普通名单和紧急接收方

§9.3.2.1 把普通和紧急写在 `Common/PrivateCall` 下的两处。普通离网名单在 `PrivateCallList` 下列零个或多个 `PrivateCallOffNetwork`，每项的 `PrivateCallProSeUser` 列 `DiscoveryGroupID` 和原写 `UserInfoID`；紧急一侧是 `EmergencyCall/MCVideoPrivateRecipient/ProSeUserID-entry`，同一接收方另有 `entry`。提纲对 `ProSeUserID-entry` 要求 `DiscoveryGroupID`、`User-Info-ID` 和 `index`。

§9.3.2.3 也把该名单的 `PrivateCallOffNetwork` 声明为 `minOccurs=0`、`maxOccurs=unbounded`。Schema 在普通分支把 `PrivateCallProSeUser`、在紧急分支把 `ProSeUserID-entry` 都声明为 `mcvideoup:ProSeUserEntryType`。类型内按序是可省的 `DiscoveryGroupID` 和必需的 `User-Info-ID`，均为 `xs:hexBinary`，这两项不声明长度分面；`IndexType` 中 `index` 为 `xs:token`，未写 `use`。保留提纲和声明各自的写法，不把 `UserInfoID` 当作另一种可接受 XML 元素名。

§9.3.2.7 的四条说明分为两类：

| 字段 | 普通私呼名单 | 紧急私呼 |
| --- | --- | --- |
| `User-Info-ID` | 用户获授权可向其发起私呼的另一 MCVideo 用户。指向 TS 24.483 §13.2.38I7。 | 私呼接收方的 ProSe 标识。指向 §13.2.38V。 |
| `DiscoveryGroupID` | UE 用于发起离网私呼的发现组标识。指向 §13.2.38I6。 | UE 用于发起离网紧急私呼的发现组标识。指向 §13.2.38U。 |

两个 `User-Info-ID` 角色句没有各自另加离网条件，也不写本机字段。两个 `DiscoveryGroupID` 角色句明确写离网。普通用途短写 `PrivateCallList/PrivateCallProSeUser`，未列结构里的 `PrivateCallOffNetwork`；紧急发现组一句短写 `EmergencyCall/MCVideoPrivateRecipient`，接收方 `User-Info-ID` 一句才列 `ProSeUserID-entry`。这些句子不是另一个 Schema 声明。同节 `UsePreConfigured` 另属紧急私呼目的选择句，不能作这四条用途的共同条件，也不证明实际呼叫或授权结果。

## MCData 一对一：按 Common 查声明，按 §.7 查角色

§10.3.2.1 的 `Common` 可列 `One-to-One-Communication`，出现时提纲列一或多 `One-to-One-CommunicationListEntry`，条目里含 `ProSeUserID-entry`。通用提纲列发现组、用户标识和 `index`，未列应用层组标识。

§10.3.2.3 同名容器在 `CommonType` 的 choice 内。容器所用类型的名单条目出现范围为 0..unbounded；条目类型的 1..unbounded 是整个 choice，不是 `ProSeUserID-entry` 自己的出现次数。后者指向 `mcdataup:ProSeUserEntryType`。该类型按序声明可省的 `DiscoveryGroupID`、可省的 `ApplicationLayerGroupID` 和必需的 `User-Info-ID`，都是 `xs:hexBinary`，无长度分面。两项可省的局部声明未写至少选一、互斥或首选顺序；不由各自出现次数判断整份 XML 接纳。

§10.3.2.7 描述的对端和发现角色如下。路径栏保留语义段的原写，不是另一个 XML 声明。

| 字段 | §10.3.2.7 打印的父路径（最后一层是 `ProSeUserID-entry`） | 字段所指；TS 24.483 指向 |
| --- | --- | --- |
| `DiscoveryGroupID` | `OffNetwork/One-To-One-Communication/One-To-One-CommunicationListEntry/ProSeUserID-entry` | UE 发起离网一对一通信所用的发现组标识；§10.2.16F。 |
| `ApplicationLayerGroupID` | `OffNetwork/One-To-One-Communication/One-To-One-CommunicationListEntry/ProSeUserID-entry` | UE 发起离网一对一通信所用的应用层组标识；§10.2.16F1。 |
| `User-Info-ID` | `Off-Network/One-To-One-Communication/One-to-One-CommunicationListEntry/ProSeUserID-entry` | 一对一通信接收方的 ProSe 标识；§10.2.16G。 |

两种组标识分别有用途和指向。原文对发现组指向 TS 23.303、TS 24.334，对应用层组指向 TS 23.304、TS 24.554。这里只定位，不推何者优先或实际发现成功。各行 `OffNetwork`、`Off-Network` 及 `to`、`To` 的不同写法不改；§.1/.3 的一对一容器在 `Common`，`OffNetworkType` 没有具名的一对一容器。不能据用途句修订声明、造出第二条声明路径或判名字等价。

**离网本机看另一处。** §10.3.2.7 的 `OffNetwork/User-Info-ID` 直接指离网本机 MCData UE，指向 TS 24.483 §10.2.112。§.1 写 `OffNetwork` 可有 0 或 1 块，直接子项印 `User-Info-Id`；§.3/.7 印 `User-Info-ID`。§.3 的 `OffNetworkType` 有 0..unbounded 的整组 choice，这不是对该直接子项单列的次数。它不是一对一列表里接收方的字段；不能把这一独立本机槽套给 MCVideo 的两条对端说明；本机项确知缺失或未知时，不据对端项填补。

两份 Schema 有类型重用：MCVideo 的 `IncomingPrivateCallList` 所用类型也可选到 `PrivateCallProSeUser`；MCData 的全局 `IncomingOne-to-OneCommunicationList` 重用 `One-to-One-CommunicationType`，紧急 `MCDataPrivateRecipient` 也含用 `ProSeUserEntryType` 的 `ProSeUserID-entry`。两业务 §.1 的入向提纲都未列上述 ProSe 项：Video 列私呼 URI 和 KMS URI 的结构，Data 列 `MCData-ID` 和 `MCData-ID-KMSURI`。Data 的普通一对一容器内，§.1 紧急接收方提纲只列 `entry`，§.3 已有的 `MCDataPrivateRecipientEntryType` 序列内 `entry` 和 `ProSeUserID-entry` 都是具名必需子项。这些是声明对照，不把普通、紧急、发起或入向的身份用途和许可搬到另一处。

## 哪个值不合格时返回 409？

各 §.6 先要求用户档符合自己的 Schema，再写这些具名字段的校验。MCData 三句只按字段分条，不按模式或对端、本机分条。八位组指二进制值的单位，表中数量不是十六进制字符数。

| 业务条款 | 字段 | 十六进制表示的八位组数 | 有 `phrase` 时建议 |
| --- | --- | --- | --- |
| MCVideo §9.3.2.6 | `User-Info-ID` | 6 | `Invalid User Info ID` |
| MCData §10.3.2.6 | `DiscoveryGroupID` | 3 | `Invalid Discovery Group ID` |
| MCData §10.3.2.6 | `ApplicationLayerGroupID` | 3 | `Invalid Application Layer Group ID` |
| MCData §10.3.2.6 | `User-Info-ID` | 6 | `Invalid User Info ID` |

已确认是本业务本字段，值不合该条的八位组数或十六进制表示要求时，XDMS 须返回 HTTP 409 Conflict 并含 XCAP `constraint-failure`。有 `phrase` 时才建议表中文字。MCVideo §9.3.2.6 没给 `DiscoveryGroupID` 同类的具名 3 八位组校验，不能套 MCData 或 MCPTT 的规则。字段缺失、记录不全、只看到 409 或建议文字，都不能反推这次值不合格。这里也不决定同时有多项问题时先查哪个、实际回包、文档接纳或解析器行为。

[MCPTT ProSe 标识](mcptt-user-profile-prose-discovery-and-user-ids.md)有自己的组、对端和本机条款。[MCPTT 紧急私呼／私告警目的](mcptt-user-profile-private-emergency-destination.md)不是上述 Video/Data 的选择器。[MCVideo 与 MCData 用户档 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)查 XUI、命名与重复预选等其他分支。[MCVideo](mcvideo-service-off-network-priority-values.md)和[MCData](mcdata-service-off-network-priority-values.md)的 ProSe 逐包优先级另查业务配置。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-prose-ids.json)
