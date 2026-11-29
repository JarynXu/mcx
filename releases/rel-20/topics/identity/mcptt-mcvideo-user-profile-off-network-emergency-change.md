# MCPTT 与 MCVideo 用户档：谁能把正在进行的离网组呼改为紧急组呼？

查 `allow-off-network-group-call-change-to-emergency`。它决定的是用户**有没有权限把已有的一通离网组呼改成紧急组呼**，不是能否新发起一通紧急组呼。

| 从哪个用户档读 | `true` 允许的变更 | 依据 |
| --- | --- | --- |
| MCPTT | 把进行中的离网组呼改为离网 **MCPTT 紧急组呼** | 表 8.3.2.7-34 |
| MCVideo | 把进行中的离网组呼改为离网 **MCVideo 紧急组呼** | 表 9.3.2.7-29 |

适用规则中这个字段明确为 `false`，该用户没有这项授权。两张表都没有指定接收指示的服务器或功能；`true` 也不证明变更已经发生。

## 字段在哪里？没有写怎么算？

| 用户档 | 用户档结构：`ruleset/rule/actions` 可含的直接子元素 | TS 24.483 [4] 的表前指向 |
| --- | --- | --- |
| MCPTT | §8.3.2.1 第 11(b)(xxxiv) 项 | §5.2.56 `EmergencyCallChange` |
| MCVideo | §9.3.2.1 第 11(b)(xxx) 项 | §13.2.102A `EmergencyCallChange` |

§8.3.2.3、§9.3.2.3 各自全局声明此元素为 `xs:boolean`，没有 `default` 或 `fixed`。两张取值表也没有规定缺项默认，因此不能把没写当成显式禁止或许可。

## MCVideo 的两个字段都写紧急组呼，怎么读？

MCPTT 容易区分：`allow-imminent-peril-change` 的表 8.3.2.7-21 写的是改为 **离网紧迫危险组呼**，不是这里的离网紧急组呼。

MCVideo 的表 9.3.2.7-20 对 `allow-imminent-peril-change` 的两行都写 **off-network MCVideo emergency group call**，与表 9.3.2.7-29 的目标文字一致。两字段仍是各自的 XML 项，表前也指向不同的管理对象元素：另一个指向 §13.2.102B 的 `ImminentPerilCallChange`。按本版保留这种差别，不把表 9.3.2.7-20 的 `emergency` 改写为 `imminent peril`。

如果 MCVideo 的两个字段分别给了 `true` 和 `false`，这两张表没有说运行时该用哪一个。不能据相同目标文字把字段合并，也不能推出两项必须同时为 `true`。

另查 [离网运行和 `allow-imminent-peril-change`](mcptt-mcvideo-user-profile-off-network-imminent-peril-change-permissions.md) 或 [紧急与紧迫危险组呼的请求和取消](mcptt-mcvideo-user-profile-group-emergency-action-permissions.md)。

依据：[3GPP TS 24.484 V20.1.0（Release 20，Stage 3）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源记录](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-off-network-emergency-change.json)
