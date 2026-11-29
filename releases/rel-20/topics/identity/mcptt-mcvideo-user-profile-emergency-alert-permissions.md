# MCPTT 与 MCVideo 用户档：能激活紧急告警，就能取消吗？

**不一定。** 对 MCPTT 和 MCVideo 用户，激活与取消紧急告警是两项独立的授权。两项都指示**为该用户执行本业务始发参与功能的服务器**。例如，MCVideo 用户适用的规则写了 `allow-activate-emergency-alert=true`、`allow-cancel-emergency-alert=false`：这位用户获准激活紧急告警，但不获准取消紧急告警。

| 用户要做的事 | 该业务用户档中的字段 | MCPTT 表 | MCVideo 表 |
| --- | --- | --- | --- |
| 激活紧急告警 | `allow-activate-emergency-alert` | 8.3.2.7-18 | 9.3.2.7-17 |
| 取消紧急告警 | `allow-cancel-emergency-alert` | 8.3.2.7-19 | 9.3.2.7-18 |

每张表的 `true` 都表示该用户获准执行本行的动作，`false` 表示不获准。取值说明的是许可，不能证明某条告警已发出或已撤销。以上表号均出自 3GPP TS 24.484 V20.1.0，Release 20，Stage 3。

**取消的是谁的告警？** 两张取消表都只写“取消一条紧急告警”，没有按告警发起人或目标设备划范围。即使取消项为 `true`，也不能据此回答“只限本人”或“可替任何人取消”。[MCData 用户档](mcdata-user-profile-emergency-alert-permissions.md)另有 `allow-cancel-emergency-alert-any-user`：表 10.3.2.7-13 明写任意用户、任意 MCData 终端上的任意**在网**紧急告警。这条不能套用到 MCPTT 或 MCVideo。

**到哪一层找？** MCPTT §8.3.2.1 和 MCVideo §9.3.2.1 的第 11(b)(xviii)、(xix) 项，把两字段依次列为 `ruleset/rule/actions` 可含的直接子元素。两业务的 Schema（§8.3.2.3、§9.3.2.3）均将它们声明为 `xs:boolean`，没有 `default` 或 `fixed`；上述四表也只解释明确的布尔值。即使完整检查适用规则后确认没有取消字段，也不能把“没写”记为显式 `false`。

## 相近问题查哪里

- 问临时组（ad hoc）的紧急告警，查[临时组告警专用字段](mcptt-mcvideo-user-profile-adhoc-group-emergency-alert-permissions.md)；问取消紧急组呼，查[组呼动作授权](mcptt-mcvideo-user-profile-group-emergency-action-permissions.md)；问撤销紧急私呼中的优先级，查[紧急私呼动作](user-profile-private-emergency-action-permissions.md)。不要用取消紧急告警的字段代替这些动作。
- 如需对照管理对象，MCPTT 两表依次指向 TS 24.483 [4] §5.2.41 `Authorised`、§5.2.42 `Cancel`；MCVideo 两表依次指向 §13.2.29 `AllowedActivateAlert`、§13.2.30 `AllowedCancelAlert`。告警过程另引 TS 24.379 [9]（MCPTT）和 TS 24.281 [28]（MCVideo）。这些是 TS 24.484 给出的指向，不是消息或执行结果。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-emergency-alert-permissions.json)
