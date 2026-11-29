# MCPTT 用户配置档：隐式归属组与获准归属组

在 MCPTT 用户配置档的 `OnNetwork` 下，`ImplicitAffiliations` 列用户隐式归属的组；`MCPTTGroupInfo` 列用户在网时获准归属的组。知道一个组 ID 出现在哪份名单，才能读该条配置的含义。名单本身不报告某次归属、订阅、入组或媒体接收的结果。

依据：3GPP TS 24.484 V20.1.0（Release 20，Stage 3）§8.3.2.1/.3/.6/.7。下表所列 TS 24.483 [4] 条号只作定位。

| 在网名单 | `entry/uri-entry`：组 ID | `entry/display-name`：给人读的名称 |
| --- | --- | --- |
| `OnNetwork/ImplicitAffiliations` | 隐式归属的组，指 §5.2.48C4 `MCPTTGroupID`。 | 隐式归属组的名称，指 §5.2.48C5 `DisplayName`。 |
| `OnNetwork/MCPTTGroupInfo` | 在网时获准归属的组，指 §5.2.48B4 `MCPTTGroupID`。 | 在网时获准归属组的名称，指 §5.2.48B5 `DisplayName`。 |

两条 ID 说明都位于 §8.3.2.7 的 `uri-entry` 段，并点名名单的 `entry`。隐式名单的名称句主语却写名单，保留原印的 `name of of`；不因此在名单下新增一个具名直子项。§8.3.2.3 的共用 `EntryType` 把 `uri-entry` 声明为必需的 `xs:anyURI`，把 `display-name` 声明为可选 `DisplayNameElementType`（扩展 `xs:string`）。名称不代替组 ID，不是服务器 URI；相同名称也不能证明相同组。邻近的 `RemoteGroupSelectionURIList` 指用户的 MCPTT ID，不是这里的组 ID，也不为这两份名单提供远程切组条件。

这两份名单描述用户的配置，不回答谁有权查询其组归属或请求变更。若问题是发起者能否查询、请求变更或建议归属，查[三项用户档许可](mcptt-user-profile-affiliation-request-permissions.md)。

## 名单可省与名单有几个条目

§8.3.2.1 各允许零或一个 `OnNetwork` 和 `OffNetwork`。在网块出现时，提纲写一个 `MCPTTGroupInfo`，含零个或多个 `entry`；可另有一个 `ImplicitAffiliations`，此名单出现时含一个或多个 `entry`。对照：离网块出现时含一个 `MCPTTGroupInfo`，提纲写一个或多个条目。

§8.3.2.3 把两份在网名单和离网 `MCPTTGroupInfo` 都声明为 `ListEntryType`，名单自身的 choice 为 `0..unbounded`。在网、离网的父模式类型还有各自独立的同样次数 choice，不能把两层数在一起。通用条目提纲另写 `index` 必需，Schema 共享的 `IndexType` 声明 `xs:token`，没有写 `use="required"`。保留这些局部写法；不由它们裁决空名单、重复条目或整份档的接受性。完整内容确认名单为空、整个模式块缺失、片段没看全是三种证据，不能相互代换，也不能由缺名单推实际没有隐式归属。

## 离网只作对照

§8.3.2.7 的 `OffNetwork/MCPTTGroupInfo/entry/display-name` 是用户在离网时获准**加入**的离网组名称，指 TS 24.483 [4] §5.2.53A `DisplayName`。离网 `uri-entry` 作为组 ID 的依据，是另一处 [GroupServerInfo 三个端点](mcptt-user-profile-group-server-info.md) 说明将地址同这个 ID 关联。不能把名称的获准加入句改写成一条平行的离网 `uri-entry` 授权说明，也不从在网的 `affiliate` 补离网角色或流程。

## 同一个组能在两份名单中出现吗？

附录 A 表 A.2.1-1 和 A.2.2-14 的两个示例都在获准归属名单列 A–D，隐式名单列 A/B，并另填 N2=3。它们展示了重叠，不规定隐式名单必须是获准归属名单的子集或两者等同。不能据此合并或去重，也不能由示例或列表长度决定怎样计入 [N2](mcptt-user-profile-count-limits.md)、是否超限或是否已成功入组。

§8.3.2.6 仍有通用 Schema 要求。它点名在网和离网组条目的 [RelativePresentationPriority 数值越界](mcptt-user-profile-priorities.md)，不把该 409 赋给名单、组 ID 或名称；[其他用户档 XCAP 校验](mcptt-user-profile-xcap-validation.md)也各按自身条件。两份名单不替[私呼对端](mcptt-user-profile-private-call-any-peer.md)、[私呼 KMS URI](mcptt-user-profile-private-call-kms-uri.md)、[多发话者](../calls/group-multi-talker-control.md)或[业务侧授权与转发上限](mcptt-on-network-service-authorization-forwarding-caps.md)作决定。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-group-affiliation-lists.json)
