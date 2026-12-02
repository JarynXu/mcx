# MCData 用户档：自己的在网状态信息、查询他人是否在网

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCData 用户配置档。

| 对象 | 字段 | 明示取值 |
| --- | --- | --- |
| 自己的在网状态信息 | `allow-presence-status`（表 10.3.2.7-9） | `true` 向该 MCData 用户表明自己的在网状态信息可用，`false` 表明不可用。这不是当前在线或离线。 |
| 查询指定 MCData 用户是否在网 | `allow-request-presence`（表 10.3.2.7-10） | `true` 表示该 MCData 用户具有这项本地查询授权，`false` 表示没有。授权不等于查询已执行或取得结果。 |

§10.3.2.1 第 11(b)(ix)–(x) 项把两者列为 `ruleset/rule/actions` 可直接包含的子元素。§10.3.2.3 分别声明为 `xs:boolean`，不指定 `default` 或 `fixed`；两张表也没给缺项的业务默认。没写和明示 `false` 不是同一件事。

表前分别指向 TS 24.483 §10.2.95 `AllowedPresenceStatus` 和 §10.2.96 `AllowedPresence`。这里只核对应关系，不由管理对象或同名字段补充规则。不把 [MCPTT](mcptt-user-profile-presence-and-private-call-availability.md) 或 [MCVideo](mcvideo-user-profile-presence-and-private-call-availability.md) 的私呼查询项套到 MCData 用户档。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-presence.json)
