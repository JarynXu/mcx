# MCPTT 用户配置档：获邀参加私呼的许可

TS 24.484 V20.1.0，Rel-20 Stage 3。对象为 MCPTT 用户档的 allow-private-call-participation，不是任意始发或来话对端许可。

| 元素值 | 表 8.3.2.7-29 怎么写 |
| --- | --- |
| `true` | 指示为该用户执行终接参与式 MCPTT 功能的服务器：该用户获准参加其收到邀请的私呼。表指向 TS 24.379 的程序；授权不等于已参加。 |
| `false` | 该行同样指向为该用户执行终接参与式 MCPTT 功能的服务器，正文提到拒绝获邀的私呼请求并指向 TS 24.379。原句缺完整谓语，不能从该行补定谁必须拒绝、发何种响应或当次结果。 |

`false` 行保留的原文片段是 “the MCPTT user to reject”。不增补 `shall` 或把拒绝归给某一端。

§8.3.2.1 第 11(b)(xxix) 项将元素列在 ruleset/rule/actions 可含的子元素内；§8.3.2.3 的全局声明为 xs:boolean，未写 default 或 fixed；表 29 未写缺项值。不把未出现当作 false。

字段对应 TS 24.483 §5.2.48G 的 `EnabledParticipation`。查始发的[发起私呼或建呼模式许可](./mcptt-user-profile-private-call-origination-modes.md)，读表 7 至 10；查始发可呼叫谁或终接可接收谁的请求，读[任意私呼对端许可](./mcptt-user-profile-private-call-any-peer.md)；那两表各自的缺项规则不适用于表 29。[MCVideo 的同名元素](./mcvideo-user-profile-private-call-origin-and-participation.md)属另一个表，不能代替这里的条款。

此表不规定缺项默认、拒绝者的完整谓语、具体响应码或两个来话权限的组合顺序，不据它断定用户已接听、私呼已建立或媒体已送达。

依据：[TS 24.484 V20.1.0 官方原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§8.3.2.1/.3/.7，表 8.3.2.7-29。
