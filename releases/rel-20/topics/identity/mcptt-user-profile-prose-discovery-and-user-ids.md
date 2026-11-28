# MCPTT 用户配置档：ProSe 发现组 ID 和用户 Info ID

`DiscoveryGroupID` 是发现组标识，值为十六进制表示的 **3 个八位组**。`User-Info-ID` 是 ProSe 用户标识，值为 **6 个八位组**。后者在不同位置可指私呼对端或离网运行的本机 UE。先认字段和位置，再查长度、用意和错误短语。

依据：3GPP TS 24.484 V20.1.0（Release 20，Stage 3）§8.3.2.1/.3/.6/.7。文中 TS 24.483 [4]、TS 23.303 [18]、TS 24.334 [19]、RFC 4825 [14] 仅指向各自来源。

## 字段标识谁？

§8.3.2.7 用 `DiscoveryGroupID` 作 ProSe 发现组标识。普通名单的 `PrivateCallList/PrivateCallProSeUser` 指 UE 发起离网私呼所用的发现组，指 TS 24.483 [4] §5.2.18；`EmergencyCall/MCPTTPrivateRecipient` 则指 UE 发起离网紧急私呼所用的发现组，指 §5.2.29C。紧急的语义句没列出中间的 `ProSeUserID-entry`，下节的 Schema 声明给出该层，不因此产生第二种 XML 放法。这个组标识不替代对端用户标识，也不等于[归属名单中的 MCPTT 组 ID](mcptt-user-profile-group-affiliation-lists.md)。

| `User-Info-ID` 的位置 | §8.3.2.7 指的对象 | TS 24.483 [4] 指向 |
| --- | --- | --- |
| `Common/PrivateCall/PrivateCallList/PrivateCallProSeUser` 内 | 用户获准向其发起私呼的另一位 MCPTT 用户。 | §5.2.19 `UserInfoID` |
| `Common/PrivateCall/EmergencyCall/MCPTTPrivateRecipient/ProSeUserID-entry` 内 | MCPTT 紧急私呼的收件人用户。 | §5.2.29D `UserInfoID` |
| `OffNetwork` 内 | 离网运行的本机 MCPTT UE。 | §5.2.58 `UserInfoID` |

两个对端句本身没另写离网条件，不把 `DiscoveryGroupID` 的离网用途照搬给它们。这里读的是配置标识：寻址、发现、授权变化、实收、实际呼叫和收件人选择要另查。§8.3.2.7 对 `entry-info` 另有离网紧急私呼采用预配置目的地址的条件，不由一个 ID 字段的存在触发。

## 提纲的拼写与 Schema 的声明

- **普通名单**：§8.3.2.1 对 `PrivateCallProSeUser` 写的是 `DiscoveryGroupID or ApplicationLayerGroupID and UserInfoID`。保留原来的名称与 or/and，不自行加括号、选优先项或当成可互换的 XML 拼法。
- **紧急收件人**：提纲的私呼 `MCPTTPrivateRecipient` 下同时列 `entry` 与 `ProSeUserID-entry`。后者的单独提纲把 `DiscoveryGroupID`、`ApplicationLayerGroupID` 分别写为可含，另写必有 `User-Info-ID` 和 `index`。不拿普通名单的 or/and 改这四项。
- **共用类型**：§8.3.2.3 的普通 `PrivateCallProSeUser` 与紧急 `ProSeUserID-entry` 都用 `ProSeUserEntryType`；其序列中的 `DiscoveryGroupID` 可选，`User-Info-ID` 必需，均为 `xs:hexBinary`，两项声明没有长度 facet、default 或 fixed。该类型没有具名的 `UserInfoID` 和 `ApplicationLayerGroupID` 子项。扩展位置不等于声明了那些名字的替代路径。它引用的 `IndexType` 是 `xs:token`、未明写 `use="required"`，和紧急条目提纲分开读。

`OffNetwork` 的提纲未列本机 `User-Info-ID`，§8.3.2.3 在该模式类型的 `0..unbounded` choice 中另列具名 `xs:hexBinary` 子项。局部声明不证明整个模式块必有该值或有缺省。入向 `IncomingPrivateCallList` 与普通名单共享 `PrivateCallListEntryType`，不因此共享普通字段的外呼对端用途或产生[接收权限](mcptt-user-profile-private-call-any-peer.md)。

## 两条值校验分开读

| 已确认的字段 | §8.3.2.6 的值要求 | 若返回含 `phrase`，建议使用 |
| --- | --- | --- |
| `DiscoveryGroupID` | 3 个八位组，以十六进制表示 | `Invalid Discovery Group ID` |
| `User-Info-ID` | 6 个八位组，以十六进制表示 | `Invalid User Info ID` |

任一已确认字段的值不符合本行要求时，XDMS 须返回 HTTP `409 Conflict`，含 XCAP `constraint-failure`；`phrase` 不是必带。已知的 3 八位组十六进制值满足发现组的本项长度与格式，不满足用户 ID 的长度。八位组数量不是字面字符数；这里不推空白、前缀、分隔符或处理先后。缺项、片段没看全、字段写成另一名字与已确认值不符是不同证据。相同状态码也不证明实际失败字段或完整响应，更不保证响应到达。整份档仍受通用 Schema 和[各自的 XCAP 检查](mcptt-user-profile-xcap-validation.md)约束；[用户优先级](mcptt-user-profile-priorities.md)、[私呼 KMS URI](mcptt-user-profile-private-call-kms-uri.md)、[转接目标](mcptt-user-profile-private-call-transfer.md)各有自己的条件。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-prose-discovery-and-user-ids.json)
