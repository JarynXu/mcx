# MCVideo 用户档：自己的在网状态、查询他人和查询私呼可用性

TS 24.484 V20.1.0 §9.3.2.1、§9.3.2.3、§9.3.2.7 表 9.3.2.7-1 至 -3，限 MCVideo 用户配置档。

| 你想判断什么 | 对应字段 | 明示取值 |
| --- | --- | --- |
| 自己的在网状态信息是否可用 | `allow-presence-status`（表 1） | `true` 告知该 MCVideo 用户自己的在网状态信息可用，`false` 告知不可用。两者都不是“在线／离线”的状态值。 |
| 能否查询指定 MCVideo 用户是否在网 | `allow-request-presence`（表 2） | `true` 表示该 MCVideo 用户有这项本地查询授权，`false` 表示没有。 |
| 能否查询其他 MCVideo 用户可否参加私呼 | `allow-query-availability-for-private-calls`（表 3） | `true` 表示该 MCVideo 用户有这项本地查询授权，`false` 表示没有。不是表 2 的在网状态查询权限。 |

§9.3.2.1 第 11(b)(i)–(iii) 项把三个字段列为 `ruleset/rule/actions` 可直接包含的子元素。§9.3.2.3 将它们分别声明为 `xs:boolean`，未指定 `default` 或 `fixed`。三张表都没给缺项定值；不能把缺项当成写了 `false`。

表 1、表 2 的前文分别指向 TS 24.483 §13.2.69 的 `AllowedPresenceStatus` 和 §13.2.70 的 `AllowedPresence`。表 3 前文说明它不在所引的 MCVideo 用户档配置管理对象中。这里仅记录 TS 24.484 的引用，不从管理对象推断其他规则。

不要用一项代替另一项，也不要据此判断某个用户此刻实际在网、可接听或查询已成功。[MCPTT 的同名字段](mcptt-user-profile-presence-and-private-call-availability.md)属于另一个用户档，按自己的条款核对。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-user-profile-presence-and-private-call-availability.json)
