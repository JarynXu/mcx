# MCPTT 与 MCVideo 用户档：谁能撤销另一名参与者的发送权限？

`allow-revoke-transmit` 管的是**这个用户有没有权撤销另一名参与者的发送权限**。假设甲的适用规则写了 `true`，乙正在发送：甲获准撤销乙的发送权限，但这不能证明甲已经撤权，也不能证明乙已经停止发送。甲自己停止发送是另一件事。

| 用户档 | 字段指示谁 | 依据 |
| --- | --- | --- |
| MCPTT | 为甲执行参与 MCPTT 功能的 MCPTT 服务器 | 表 8.3.2.7-35 |
| MCVideo | 为甲执行参与 MCVideo 功能的 MCVideo 服务器 | 表 9.3.2.7-30 |

两表中的 `false` 都表示甲没有这项授权。表中只写**参与功能**，没有写始发或终接，也没有列出系统里谁还能执行撤权。

## XML 没写这个字段，算不算禁止？

不能单凭缺项判定。MCPTT 用户档 §8.3.2.1 第 11(b)(xxxv) 项、MCVideo 用户档 §9.3.2.1 第 11(b)(xxxi) 项，都把它列为 `ruleset/rule/actions` 可含的直接子元素，不在 `anyExt` 下。§8.3.2.3、§9.3.2.3 分别全局声明它为 `xs:boolean`，没有 `default` 或 `fixed`。上面两张表只说明显式的 `true` 和 `false`，未规定缺项时取哪一个。

## 为什么在管理对象里找不到？

两张表前面分别说明：这个元素**不在** TS 24.483 [4] 指定的本业务用户配置档管理对象（MO）中。这与 TS 24.484 在用户档 XML 中定义该元素并不矛盾；也不能由此推出离网时禁止撤权。

如果要查的是撤权消息隔多久重发，而不是谁获准撤权，另读 [MCPTT 的 Floor Revoke 重发](mcptt-on-network-floor-message-retries.md)或 [MCVideo 的 Revoke 重发](mcvideo-on-network-r14-transmission-retries.md)。

依据：[3GPP TS 24.484 V20.1.0（Release 20，Stage 3）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源记录](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-revoke-transmit.json)
