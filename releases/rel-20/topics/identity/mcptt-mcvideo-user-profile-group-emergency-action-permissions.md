# MCPTT 与 MCVideo：谁能请求或取消紧急组呼、紧迫危险组呼？

**先分呼叫类型，再分用户要请求还是取消。** 即使同一份用户档允许请求紧急组呼，也不能据此认定用户有权取消它。四项授权都指示**为该用户执行本业务始发参与功能的服务器**：`true` 表示用户获准做本行的事，`false` 表示不获准。授权不是一次呼叫的执行结果。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。MCPTT 查 §8.3.2.7；MCVideo 查 §9.3.2.7。

| 用户要做什么 | 用户档字段 | MCPTT 表 | MCVideo 表 |
| --- | --- | --- | --- |
| 请求紧急组呼 | `allow-emergency-group-call` | 8.3.2.7-12 | 9.3.2.7-11 |
| 取消紧急组呼 | `allow-cancel-group-emergency` | 8.3.2.7-14 | 9.3.2.7-13 |
| 请求紧迫危险组呼 | `allow-imminent-peril-call` | 8.3.2.7-16 | 9.3.2.7-15 |
| 取消紧迫危险组呼 | `allow-cancel-imminent-peril` | 8.3.2.7-17 | 9.3.2.7-16 |

**“取消”的对象要看原表。** 上面两项取消都写取消相应的**组呼**。相邻的私呼表（8.3.2.7-15、9.3.2.7-14）才写取消紧急私呼**中的紧急优先级**。不能从组呼表推出“取消一定挂断”或“降回普通优先级”；它们也不是撤销紧急告警的授权。

例如，同一条适用规则写了 `allow-imminent-peril-call=true`、`allow-cancel-imminent-peril=false`。始发参与功能收到的两项指示分别是：该用户可以请求紧迫危险（imminent peril）组呼，但无权取消这种组呼。第一项字段名里没有 `group`，取值表却明写是组呼。

## XML 放在哪里？没有字段怎么算？

MCPTT §8.3.2.1 与 MCVideo §9.3.2.1 的第 11(b) 项，都把四个字段列为 `ruleset/rule/actions` 可以包含的直接子元素，对应 xii、xiv、xvi、xvii。两份 §.3（§8.3.2.3、§9.3.2.3）均把它们全局声明为 `xs:boolean`，没有 `default` 或 `fixed`。八张组呼表也未给缺项指定默认：没写取消许可，不能当成明确写了 `false`。

## 管理对象与相邻规则

表前分别指向 TS 24.483 [4] 的下列管理对象元素。组呼过程另引 TS 24.379 [9]（MCPTT）和 TS 24.281 [28]（MCVideo）；这里不据这些引用推断某条 SIP 消息或响应码。

| 用户动作 | MCPTT 所引元素 | MCVideo 所引元素 |
| --- | --- | --- |
| 请求紧急组呼 | §5.2.33 `Enabled` | §13.2.38C `Enabled` |
| 取消紧急组呼 | §5.2.35 `CancelMCPTTGroup` | §13.2.38D `CancelMCVideoGroup` |
| 请求紧迫危险组呼 | §5.2.37 `Authorised` | §13.2.38F `Authorised` |
| 取消紧迫危险组呼 | §5.2.38 `Cancel` | §13.2.38G `Cancel` |

这八张表写“组呼”，没有限定为“预先安排的组呼”。若问题指定临时组呼，另查[临时组呼专用权限](mcptt-mcvideo-user-profile-adhoc-group-call-permissions.md)；这里不规定两套字段如何组合。要问能否用告警组建呼，查[临时组紧急告警权限](mcptt-mcvideo-user-profile-adhoc-group-emergency-alert-permissions.md)。要问组呼打给谁，查 [MCPTT 目的组选择](mcptt-user-profile-group-destination.md)或 [MCVideo 紧急组目的](mcvideo-mcdata-user-profile-group-emergency-destination.md)。要问私呼的紧急优先级，查[紧急私呼动作](user-profile-private-emergency-action-permissions.md)。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-group-emergency-action-permissions.json)
