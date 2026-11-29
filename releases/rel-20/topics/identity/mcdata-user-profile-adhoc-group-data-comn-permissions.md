# MCData 用户档：临时组数据通信的六项权限

**收到邀请时，MCData 用户档的参加权限指示给终接参与功能；发起请求看另一项。** 紧急（emergency）和紧迫危险（imminent peril）的请求也各有自己的字段。

依据：3GPP TS 24.484 V20.1.0（Release 20，Stage 3）§10.3.2.7。每行的 `true` 表示该 MCData 用户获准做表中所列动作，`false` 表示不获准。角色列保留表中为该用户执行相应功能的 MCData 服务器。

| 用户要做的事 | 用户档字段 | 指示给谁 | 取值表 |
| --- | --- | --- | --- |
| 请求临时组数据通信 | `allow-adhoc-group-data-comn` | 始发参与功能 | 10.3.2.7-30 |
| 参加自己受邀的临时组数据通信 | `allow-adhoc-group-data-comn-participation` | 终接参与功能 | 10.3.2.7-31 |
| 请求紧急临时组数据通信 | `allow-emergency-adhoc-group-data-comn` | `true`：参与功能；`false`：始发参与功能 | 10.3.2.7-32 |
| 请求紧迫危险临时组数据通信 | `allow-imminent-peril-adhoc-group-data-comn` | 始发参与功能 | 10.3.2.7-33 |
| 接收临时组数据通信的参加者信息 | `allow-to-recv-adhoc-group-data-comn-participants-info` | 终接参与功能 | 10.3.2.7-34 |
| 修改临时组数据通信的参加者信息 | `allow-to-modify-adhoc-group-data-comn-participants-info` | 控制功能 | 10.3.2.7-35 |

表 -32 的 `true` 行只印 *participating MCData function*；`false` 行印 *originating participating MCData function*。不能给 `true` 行补上 *originating*，也不能把没有这个限定读成任一参与功能都能处理。表 -30 没有说通用请求只限普通优先级；若 -30 为 `false`、-32 为 `true`，这几张表没有说明如何合并两项许可或哪项优先。

**区分参加和操作参加者信息。** 表 -31 只谈受邀后参加，不能从它推出发起权限。表 -34 的接收许可与 -35 的修改许可分开；修改对象是参加者信息，不能据此断定能增删组成员。若查的是[告警的参加者信息或使用告警所用的临时组建立数据通信](mcdata-user-profile-adhoc-group-emergency-alert-permissions.md)，另查表 -28/-29。相比之下，[MCPTT 与 MCVideo 临时组呼](mcptt-mcvideo-user-profile-adhoc-group-call-permissions.md)的受邀参加行指示给始发参与功能，不能拿来替换 MCData 表 -31。系统在网能否支持这类通信，另看[业务配置](mcdata-on-network-adhoc-group-data-config.md)。

## 从用户档查这六项

§10.3.2.1 第 11(b)(xx) 项 K 至 O、T 将六项列在 `ruleset/rule/actions/anyExt`；中间 P 至 S 是告警相关项。§10.3.2.3 在 MCData 用户档命名空间全局声明六个 `xs:boolean`，没有 `default` 或 `fixed`；`anyExtType` 允许零到多个通配子元素，`processContents="lax"`。取值表没有给缺项默认值，确认缺项不能按 `false` 读。§10.3.2.6 要求整档符合 Schema，没有为这六项单列 HTTP 409 条件。

这十二行都外引 TS 24.282 [25] 的 MCData 信令过程。表 -35 前文将字段对应到 `AuthModifyComnParticipantInfo`（§10.2.97K12），却打印 **TS 24.483 [3]**；本版 §2 的 [3] 是 TS 22.179，[4] 才是 TS 24.483。这个不一致出现在 MO 对应关系的外引，表 -35 两行对控制功能的指示没有改变。用户档授权不能单独证明请求已接纳、信息已收到或修改已经生效。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-adhoc-group-data-comn-permissions.json)
