# MCPTT 私呼的话权控制信令：用户是否获准保护？

MCPTT 用户配置档的 `allow-private-call-floor-control-protection` 管**话权控制信令**，不管媒体。TS 24.484 V20.1.0 表 8.3.2.7-23 的两行都告诉为该用户执行始发参与功能的 MCPTT 服务器：在网和离网私呼中，这名用户是否获准保护话权控制信令的**保密性和完整性**。

| 适用规则里怎么写 | 能判定什么 |
| --- | --- |
| `true` | 用户获准作上述保护。不能据此断定某次私呼启用了保护。 |
| `false` | 用户不获准作上述保护。这不是拒绝私呼的指示，也不能据此断定实际信令是明文。 |
| 没写该项 | 表 23 没给缺省值，不能按这两行推断准许或不准许。 |

该字段是 §8.3.2.1 第 11(b)(xxiii) 项，直接列在 `ruleset/rule/actions` 下，可以不写。§8.3.2.3 把它声明为全局 `xs:boolean`，没有 `default` 或 `fixed`。附录 A.2.1 表 A.2.1-1 的 HTTP PUT 示例**显式写了** `true`，不是缺项的例子。表 23 前的对应关系指向 TS 24.483 [4] §5.2.25 的 `AllowedFloorControlProtection`；此处只定位管理对象，不引入该外部条款的内容。

例如，表 8.3.2.7-22 的[私呼媒体保护](mcptt-mcvideo-user-profile-private-call-media-protection.md)为 `true`、表 23 的话权控制信令项为 `false`：同一用户获准保护媒体，却未获准保护话权控制信令。表 22 给媒体项写的默认 `true` 不适用于表 23。[服务器间的业务配置](mcptt-on-network-signalling-protection-config.md)又是另一项：§8.4.2.7 第 39 项的 `allow-floor-control-protection` 管服务器之间是否启用话权控制信令保护。表 23 不能代它判定服务器配置，也不说明离网私呼经过服务器。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-private-call-floor-control-protection.json)
