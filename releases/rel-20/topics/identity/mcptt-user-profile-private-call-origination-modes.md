# MCPTT 用户档：发起私呼、手动、自动与强制自动是四项许可

TS 24.484 V20.1.0，Rel-20 Stage 3，MCPTT 用户配置档。本页四个值表指示为该用户执行始发参与式 MCPTT 功能的服务器。

| 元素与取值表 | `true` | `false` 或缺项 |
| --- | --- | --- |
| `allow-private-call`（表 7） | 获准请求发起私呼；接收人须是表中 `PrivateCall` 内 `entry` 指明的 MCPTT 用户。 | 指示始发服务器拒绝私呼请求；只有这一表明文把元素缺项取为 `false`。 |
| `allow-manual-commencement`（表 8） | 获准请求手动开始的私呼。 | 未获准请求手动开始的私呼；值表未写缺项值。 |
| `allow-automatic-commencement`（表 9） | 获准请求自动开始的私呼。 | 未获准请求自动开始的私呼；值表未写缺项值。 |
| `allow-force-auto-answer`（表 10） | 获准请求私呼并强制自动开始。 | 未获准请求私呼并强制自动开始；值表未写缺项值。 |

§8.3.2.1 项 11(b)(vii)–(x) 将四元素列为 ruleset/rule/actions 可含的子元素。§8.3.2.3 声明为全局 xs:boolean，均无 default 或 fixed。表 7 的缺项语义来自正文，不是 Schema 写入值；不把它套到表 8–10。

表 7 的接收人条件使用正文的 `entry` 写法，并指向 TS 24.483 §5.2.16 的 `UserList`，不把这个拼写判为独立 XML 元素。[任意私呼对端许可](./mcptt-user-profile-private-call-any-peer.md)的表 27 另述任意目标；两表不能据此排出执行优先级。[获邀私呼参与](./mcptt-user-profile-private-call-participation.md)是终接功能，不是发起许可。

四个字段按顺序分别对应 TS 24.483 的 `Authorised`（§5.2.13）、`ManualCommence`（§5.2.20）、`AutoCommence`（§5.2.21）、`AutoAnswer`（§5.2.22）。值表引用 TS 24.379 的程序。不从四表推导字段的组合顺序、未明写的默认、实际放行、被叫应答或媒体结果，不把被邀参加许可搬到始发。

[限制私呼失败原因通知](./mcptt-user-profile-private-call-failure-restriction.md)另见表 11，不是发起或建呼模式许可。

依据：[TS 24.484 V20.1.0 官方原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§8.3.2.1/.3/.7，表 8.3.2.7-7 至 -10。
