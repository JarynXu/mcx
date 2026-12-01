# MCPTT 用户档：自己的在网状态、查询他人和查询私呼可用性

TS 24.484 V20.1.0，Rel-20 Stage 3，MCPTT 用户配置档。三个布尔元素分别对应三个含义；只查值表，不当作一次在线状态查询结果。

| 元素与表 | `true` | `false` | TS 24.483 对照 |
| --- | --- | --- | --- |
| `allow-presence-status`（表 1） | 向该 MCPTT 用户表明其自身在网状态信息可用。 | 向该用户表明其自身在网状态信息不可用。 | 对应 TS 24.483 §5.2.48E 的 AllowedPresenceStatus。 |
| `allow-request-presence`（表 2） | 该用户获本地授权，可询问某一指定 MCPTT 用户是否在网。 | 该用户没有这项本地查询授权。 | 对应 TS 24.483 §5.2.48F 的 AllowedPresence。 |
| `allow-query-availability-for-private-calls`（表 3） | 该用户获本地授权，可查询其他 MCPTT 用户可否参加私呼。 | 该用户没有这项本地查询授权。 | 表前说明该元素不出现在所引 TS 24.483 的 MCPTT 用户档配置管理对象中。 |

§8.3.2.1 第 11(b)(i)–(iii) 项列在 ruleset/rule/actions 可含的子元素内；§8.3.2.3 为全局 xs:boolean，未写 default/fixed。三张取值表均未给缺项默认，不能以未填代替 false。

「自己的在网状态信息可用」不是「用户现在在网」。后两项是本地查询许可，不是被查用户的信息或通话结果。若问业务必须支持什么，另查[在网私用通信的查询需求](../calls/private-communication-presence-and-capability-queries.md)，那是 Stage 1 而非配置值判定。

不能从档案值确定用户实际在网、被叫可接听、全局查询范围或实际查询结果，也不把私呼可用性与在网状态视为同一项授权。

依据：[TS 24.484 V20.1.0 官方原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§8.3.2.1/.3/.7，表 8.3.2.7-1 至 -3。
