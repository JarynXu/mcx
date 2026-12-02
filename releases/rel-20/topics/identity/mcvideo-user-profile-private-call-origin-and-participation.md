# MCVideo 私呼：请求发起、任意对端与受邀参与

A 想向 B 发起私呼，先区分两个问题：A 有没有请求私呼的许可，A 是否获准向任意对端请求。B 能否参加受邀私呼，是第三个问题。手动开始、普通自动开始和强制自动开始的请求各有模式许可。所有始发权限面向为 A 执行始发参与功能的 MCVideo 服务器；受邀参与权限面向为 B 执行终接参与功能的服务器。这里不规定检查顺序。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3，MCVideo 用户配置档 §9.3.2。

| 查什么 | 动作字段与取值表 | 已配置 `true` | 已配置 `false`／确认缺项 |
| --- | --- | --- | --- |
| A 能否请求发起私呼 | `allow-private-call`，表 9.3.2.7-6 | A 获准按所引 TS 24.281 请求发起私呼。 | `false` 指示为 A 执行始发参与功能的 MCVideo 服务器按所引 TS 24.281 拒绝私呼请求。确认此元素缺项时须取 `false`。 |
| A 能否请求手动开始的私呼 | `allow-manual-commencement`，表 9.3.2.7-7 | A 获准按所引 TS 24.281 请求手动开始的私呼。 | `false` 表示 A 未获准这样请求。表 7 未规定缺项值，也未指定具体拒绝动作或报文。 |
| A 能否请求自动开始的私呼 | `allow-automatic-commencement`，表 9.3.2.7-8 | A 获准按所引 TS 24.281 请求自动开始的私呼。 | `false` 表示 A 未获准这样请求。表 8 未规定缺项值，也未指定具体拒绝动作或报文。 |
| A 能否请求私呼并要求强制自动开始 | `allow-force-auto-answer`，表 9.3.2.7-9 | A 获准按所引 TS 24.281 提出这类请求。 | `false` 表示 A 未获准提出这类请求。表 9 未规定缺项值、具体拒绝动作或报文，也不说明被叫是否实际自动开始。 |
| A 能否请求向任一 MCVideo 用户发起私呼 | `allow-private-call-to-any-user`，表 9.3.2.7-25 | A 获准请求发起私呼。目标可以是任一 MCVideo 用户，不限于表中 `PrivateCall` 所述的 `entry`。 | `false` 指示为 A 执行始发参与功能的 MCVideo 服务器拒绝私呼请求。确认动作元素缺失时也按此行读；表没写“只拒绝名单外”。 |
| B 能否参加其受邀的私呼 | `allow-private-call-participation`，表 9.3.2.7-27 | B 获准参加自己受邀的私呼。这个字段面向为 B 执行终接参与功能的 MCVideo 服务器。 | `false` 行提到拒绝受邀的私呼请求，但原句分句不完整。此表未规定缺项值。 |

表 9.3.2.7-27 的 `false` 行在对终接参与功能的指示中原印 “that the MCVideo user to reject private call requests that they are invited to”。它明确提到该用户受邀的私呼和拒绝，但没有清楚写出由谁发送拒绝消息。不能把它改读为“终接服务器必须发送拒绝”，也不能据此填写报文、状态码或已发生的拒绝。这里只照录相关片段，不替原句补主语或谓语。

## 表 25 写的是 `PrivateCall`，不是来话名单

表 9.3.2.7-25 的 `true` 行原写 `PrivateCall` 中的 `entry`，没有写 `PrivateCallList` 或 `IncomingPrivateCallList`。按 §9.3.2.1 的 8(d)(i)，配置结构另列 `Common/PrivateCall/PrivateCallList`，其在网项为 `PrivateCallOnNetwork/PrivateCallURI`，离网项另列。§9.3.2.3 将在网 `PrivateCallURI` 声明为 `EntryType`，具名 `uri-entry` 为 `xs:anyURI`。§9.3.2.7 的条目语义另外沿在网层次指到 `PrivateCallURI`，标识配置用户获准向其发起私呼的 MCVideo ID。

保留表格和结构的原写，不把表中的短语当成一个额外的直接 XML 子项，也不把结构中的来话名单搬进这条发起许可。在网目标列名没有为表 25 的 `false` 行增加豁免。[对端标识与 KMS URI](mcvideo-mcdata-user-profile-peer-kms-uri.md)另查地址与密钥服务。

## 看适用的动作，再区分缺项与未知

§9.3.2.1 的 11(b)(vii)–(x)、11(b)(xxvi)、11(b)(xxviii) 把六项直接列在 `ruleset/rule/actions`；§9.3.2.3 分别全局声明为 `xs:boolean`，未写 `default` 或 `fixed`。表 6 和表 25 明写各自的元素缺项取 `false`，不是 Schema 自动补写。只看到半份档案或看到异常值，都不能说已经确认缺项。§9.3.2.6 有整档 Schema 要求，对表 25 和表 27 的字段未单列 409 条件或错误短语。

六表均指向 TS 24.281 [28] 的过程。本版引用 TS 24.483 [4] 的 `AuthorisedAny`（§13.2.38I1）与 `EnabledParticipation`（§13.2.87A），分别对应表 25 和 27；表 6 对应 §13.2.38I 的 `Authorised`，表 7 对应 §13.2.38J 的 `ManualCommence`。表 8 的表前说明指向 §13.2.38K 的 `AutoCommence`，原文印 TS 24.4283 [4]，但 §2 的 [4] 列为 TS 24.483。保留两处原写，不把引文编号差异当成已核实的外部映射。表 9 的表前说明对应 TS 24.483 §13.2.38M 的 `AutoAnswer`。六项配置不证明已经邀约、应答或建呼，也不给出规则的检查顺序或组合方式。查[来自哪些用户的来话权限](mcvideo-mcdata-user-profile-incoming-any.md)走独立的表 37；[MCPTT 的同名字段](mcptt-user-profile-private-call-any-peer.md)另按 MCPTT 原文读取。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-user-profile-private-call-origin-and-participation.json)
