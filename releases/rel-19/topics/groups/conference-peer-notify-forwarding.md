# MCPTT 收到对侧的会议状态 NOTIFY：谁保存，转给谁？

先确认这份 SIP `NOTIFY` 对应本侧先前发出的 `conference` 订阅。**控制侧转给其他已订阅参与者；非控制侧还要保存会议状态，再转给已订阅的 MCPTT 客户端。** 这是接到对侧通知后的处理，不是新建订阅，也不是本侧发现有人加入或离开后自行发通知。

| 收到对侧通知的是谁？ | 本侧按哪几步处理？ | 转给谁？ |
| --- | --- | --- |
| 控制 MCPTT 功能（CF） | 按 RFC 6665、RFC 4575 处理；按 §6.3.3.4 修改 `NOTIFY`；按 TS 24.229 转发。 | **所有其他**订阅了 `conference` 的参与者。临时组里的 NCF 也算参与者，仍要有订阅。 |
| 非控制 MCPTT 功能（NCF） | 按 RFC 6665、RFC 4575 处理；**依据收到的 `NOTIFY` 内容保存会议信息**；按 §6.3.4.3 修改；按 TS 24.229 转发。 | **所有已订阅的 MCPTT 客户端**。这里没说要再发给所有参与者。 |

例如 CF 收到了 NCF A 的状态。另一侧 NCF B 若是同一临时组中的其他参与者且已订阅，就属于这条 CF 转发规则的收件人；同组但没有订阅的客户端不属于。CF 向 B 发了请求，不表示 B 已收到或已更新本地状态。CF 这一收件段未列保存步骤，不能据此断言 CF 在别处不会维护状态。[§10.1.3.4.3 收件入口及前两步，印刷页 360](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=361)；[同条第 3 项及注，印刷页 361](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=362)；[§10.1.3.5.3 收件步骤 1–4，印刷页 363](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=364)。

## 没收到对侧 NOTIFY，也可能由本侧发送

| 本地过程 | 本条列的触发和收件人 |
| --- | --- |
| **CF §10.1.3.4.2** | 收到按 §10.1.3.4.1 处理的订阅，或预安排、chat、ad hoc 组会话收到参与者 BYE／加入新参与者。生成包的一项写**已订阅的 MCPTT 客户端**，发送 `NOTIFY` 的一项写**已订阅的参与者**。 |
| **NCF §10.1.3.5.2** | 预安排或 chat 组会话收到参与者 BYE／加入新参与者。原文在生成和发送两项都写**已订阅的参与者**；不要套用上面的收件转发集合，也不要从 CF 那一项补上 ad hoc。 |

CF 本地生成用 §6.3.3.4，NCF 用 §6.3.4.3。两个本地过程都不以收到对侧通知为入口。[§10.1.3.4.2 触发，印刷页 359](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=360)；[§10.1.3.4.2 生成与发送，印刷页 360](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=361)；[§10.1.3.5.2，印刷页 362](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=363)。

## 同一个通知，收件人和正文的参与者列表分开看

按两个通知构造条款，发送角色的 `P-Asserted-Identity` 用本角色的公共服务身份。下面是 `application/vnd.3gpp.mcptt-info+xml` 正文里的业务标识；`mcptt-request-uri` 是 XML 元素，不是 SIP 请求行：

| 构造方 | `mcptt-calling-group-id` | XML `mcptt-request-uri` |
| --- | --- | --- |
| **CF** | MCPTT 组 ID | 目标是用户时填该用户的 MCPTT ID；目标是 NCF 时填**组成组 ID**。 |
| **NCF** | **组成组 ID** | 目标是用户时填该用户的 MCPTT ID；目标是 CF 时填**临时组 ID**。 |

`application/conference-info+xml` 正文另有 `<user>` 列表。CF 不为 NCF 生成 `<user>`，即使 NCF 在临时组会话中算参与者。NCF 不把 CF 当作单独的 `<user>` 写入正文；按 §6.3.4.3，要带上已保存的 CF 会议状态和本侧参与者的状态。某个功能不出现在 `<user>` 中，不等于它不是 SIP 收件人。条款也没把存入的状态说成始终完整的快照。[§6.3.3.4 的身份，印刷页 151](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=152)；[§6.3.3.4 的正文，印刷页 152](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=153)；[§6.3.4.3 的身份与正文，印刷页 158](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=159)；[§6.3.4.3 的对侧目标和会议状态正文，印刷页 159](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=160)。

要查还没发出的订阅，见[两侧如何发起](conference-peer-subscription-setup.md)；收到状态后如何处理全量、增量和版本断档，见[按 RFC 4575 合并](conference-state-merge.md)；到期或退订另查[订阅终止](conference-subscription-termination.md)。
