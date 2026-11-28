# MCPTT 用户配置档：紧急私呼和在网私紧急告警的目的选择

紧急私呼的 `UsePreConfigured` 分两条：**在网读条目 URI，离网读 ProSe 用户标识**。在网私紧急告警也能直接取配置 URI，但只有它的条文另写了 `LocallyDetermined` 且没有当前选中用户时取 URI。两处都选择用户，不使用[紧急组业务的当前组选组和专用组规则](mcptt-user-profile-group-destination.md)。

依据：3GPP TS 24.484 V20.1.0（Release 20，Stage 3）§8.3.2.1/.3/.7，§8.3.2.6 仅比较校验。文中 TS 24.483 [4] 条号只用来定位引用。

## 紧急私呼：先认属性，再认配置目的的运行模式

属性在 `Common/PrivateCall/EmergencyCall/MCPTTPrivateRecipient/entry` 上。§8.3.2.7 的这一组句子对应 TS 24.483 [4] §5.2.29F `Usage`。

| §8.3.2.7 | 条件 | 目的来源 |
| --- | --- | --- |
| a) | `LocallyDetermined` | 该 MCPTT 用户所选 MCPTT 用户的 MCPTT ID。父句和 a) 没另写运行模式；不因省写推断某模式实际支持。 |
| b) | 在网紧急私呼，`UsePreConfigured` | 收件人容器的 `entry/uri-entry`。 |
| c) | 离网紧急私呼，`UsePreConfigured` | 同一收件人容器的 `ProSeUserID-entry/User-Info-ID`。 |

`entry` 与 `ProSeUserID-entry` 是兄弟项。离网分支换的是目的值的来源，不把 `entry-info` 属性移到 ProSe 条目上，也不把离网本机 ID 当对端；身份和取值检查见[ProSe 发现组与用户标识](mcptt-user-profile-prose-discovery-and-user-ids.md)。只知道 `UsePreConfigured`、不知道运行模式，不能在 URI 和 ProSe ID 中选一项。这里也没有写 `LocallyDetermined` 且无已选用户时的私呼回退。

## 在网私紧急告警：谁没有选中，何时才走 URI？

条目在 `OnNetwork/PrivateEmergencyAlert/entry`，对应 TS 24.483 [4] §5.2.48J6 `Usage`。§8.3.2.7 的父句限定在网：

- a) `LocallyDetermined` 指用户所选 MCPTT 用户的 MCPTT ID。
- b) 取同一 `entry` 的 `uri-entry`：i) `UsePreConfigured` 不以当前是否选了用户为条件；**或** ii) `LocallyDetermined` 且没有当前选中的 MCPTT 用户。

原文 a) 末尾是 `and`，b) 内 i) 与 ii) 用 `or`。这不是要求属性同时取两个值，也不要求同次使用两份目的地址。若 `LocallyDetermined` 且同次明确没有选中任何用户，告警的 b)(ii) 指条目 URI；换成紧急私呼则没有这条回退。告警里只有日志没记录选中用户、读不到 ID 或前一步失败，都不是已知无选中用户。即使条文已指向条目 URI，没取得该值也不能从记录读出实际目的。

## 私告警多印的 EmergencyAlert 层在哪里？

§8.3.2.7 的 `uri-entry` 和 `display-name` 两句都印成：`entry` 在 `EmergencyAlert` 内，再在 `PrivateEmergencyAlert` 内。前一句指在网私紧急告警的收件人 MCPTT 用户，指 TS 24.483 [4] §5.2.48J4 `ID`；后一句指同角色的显示名称，指 §5.2.48J5 `DisplayName`。显示名不替代目的 ID。

同节 `entry-info` 的 Usage 句写的是 `PrivateEmergencyAlert` 直接含 `entry`，没有这层 `EmergencyAlert`。§8.3.2.1 在零或一个 `OnNetwork` 的提纲下要求一个 `PrivateEmergencyAlert`，与 `anyExt` 并列，内含 `entry`。§8.3.2.3 的 `OnNetworkType` 为 `0..unbounded` choice，具名声明 `PrivateEmergencyAlert` 的类型为 `EmergencyAlertType`；该类型的序列直接声明 `entry`。类型名不是中间元素。两条语义句的印法要保留，不因此增造第二条 XML 路径，也不据本项次数判断整档或重复项接纳。

## 选目的不改变条目结构

紧急私呼提纲列零或一个 `EmergencyCall`。Schema 在 `MCPTTPrivateCallType` 中把它声明为可选；`EmergencyCallType` 的 choice 包含私呼收件人、组发起及扩展选项。选中私呼收件人分支时，`MCPTTPrivateRecipientEntryType` 的序列声明必需的 `entry` 和 `ProSeUserID-entry`。不把这两个子项强加给其他 choice 选项。

两种私业务实际使用 `EntryType` 的条目都要求 `uri-entry`（`xs:anyURI`），`display-name` 可选。选中用户或离网 ProSe ID 不移除这项 URI 结构要求。提纲的 `entry-info` 可选；Schema 属性未写 `use`、`default` 或 `fixed`。§8.3.2.7 称属性为 string；§8.3.2.3 的 `EntryInfoTypeList` 基于 `xs:normalizedString`，列 `UseCurrentlySelectedGroup`、`DedicatedGroup`、`UsePreConfigured`、`LocallyDetermined` 四值。这里两类私业务只说明后两个，没有属性缺项默认。§8.3.2.6 的[通用 Schema 校验](mcptt-user-profile-xcap-validation.md)仍在，不为这项 selector 另列具名 409。

这些是目的来源规则，不证明[私呼授权](mcptt-user-profile-private-call-any-peer.md)、[紧急状态或告警动作](../calls/emergency-private-call-state.md)、实际发送、收到或接纳。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-private-emergency-destination.json)
