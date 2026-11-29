# MCPTT 与 MCVideo 用户档：离网运行和离网组呼变更的权限

**允许离网运行，不等于允许变更一通正在进行的离网组呼。** 两个动作查不同字段。MCPTT 和 MCVideo 都有这两个字段，但组呼变更的表不能互换。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。按用户所属业务的适用规则读取。

| 要判断的动作 | 字段 | MCPTT | MCVideo |
| --- | --- | --- | --- |
| 用户是否获准离网运行 | `allow-offnetwork` | 表 8.3.2.7-20 | 表 9.3.2.7-19 |
| 用户是否获准变更正在进行的离网组呼 | `allow-imminent-peril-change` | 表 8.3.2.7-21：改成**离网紧迫危险组呼** | 表 9.3.2.7-20：正文写改成**离网 MCVideo 紧急组呼** |

- **离网运行：** 两业务的取值表都指示为该用户执行本业务始发参与功能的服务器。值为 `true`，该用户获准离网运行；值为 `false`，不获准。两表都没给这个字段设默认。
- **MCPTT 组呼变更：** `true` 指示为该用户执行始发参与功能的 MCPTT 服务器，允许该用户把一通正在进行的离网 MCPTT 组呼改为离网紧迫危险组呼；`false` 指示不允许。表中 `true` 行另写此字段的默认值是 `true`。
- **MCVideo 组呼变更：** 同名字段在 `true` 和 `false` 行分别写允许和不允许把一通正在进行的离网组呼改为 “off-network MCVideo emergency group call”。字段名含 `imminent-peril`，两行的目的呼叫类型都写 `emergency`。按本版印文保留；不能用 MCPTT 表把它改成紧迫危险组呼。这两行以 “Indicates” 开头，未点名接收指示的功能，也未给默认值。

## 缺项怎么判？

两业务 §8.3.2.1、§9.3.2.1 的第 11(b)(xx)、(xxi) 项都把两字段列为 `ruleset/rule/actions` 可含的直接子元素。Schema（§8.3.2.3、§9.3.2.3）分别全局声明为 `xs:boolean`，没有 `default` 或 `fixed`。

例如，完整读到适用规则后确认没有写 `allow-imminent-peril-change`。MCPTT 有表文给出的默认 `true`，不是 XML 校验器替用户补写了这一项；MCVideo 这张表没有对应默认。没有读到适用规则时，不能当成已经确认缺项。

## 所引管理对象

| 字段 | MCPTT 在 TS 24.483 [4] 的指向 | MCVideo 在 TS 24.483 [4] 的指向 |
| --- | --- | --- |
| `allow-offnetwork` | §5.2.50 `Authorised` | §13.2.89 `Authorised` |
| `allow-imminent-peril-change` | §5.2.57 `ImminentPerilCallChange` | §13.2.102B `ImminentPerilCallChange` |

这里核的是用户档授权。两张离网运行表和 MCPTT 变更表分别指向本业务过程：MCPTT 为 TS 24.379 [9]，MCVideo 离网运行为 TS 24.281 [28]。不从这些指向补写 MCVideo 变更表，也不据此判断具体通信怎样合并两项权限、发什么消息或是否变更成功。

问新请求或取消一通紧急／紧迫危险组呼，查[组呼动作授权](mcptt-mcvideo-user-profile-group-emergency-action-permissions.md)。问离网信令或媒体优先级，分别查 [MCPTT 离网优先级](mcptt-service-off-network-priority-values.md)和 [MCVideo 离网优先级](mcvideo-service-off-network-priority-values.md)。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-off-network-imminent-peril-change-permissions.json)
