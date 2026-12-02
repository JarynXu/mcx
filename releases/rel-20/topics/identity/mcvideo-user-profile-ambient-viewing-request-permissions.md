# MCVideo 用户档：远程与本地发起环境查看的请求权限

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCVideo 用户配置档。 两个字段都指示**为请求者执行控制（controlling）MCVideo 功能的服务器**。它们判断用户能否提出相应请求，不说明目标端怎么处理。

| 请求 | 配置字段 | 明确给出值时 |
| --- | --- | --- |
| 远程发起的环境查看呼叫 | 表 9.3.2.7-33：`allow-request-remote-initiated-ambient-viewing` | `true` 获准、`false` 未获准按所引 TS 24.281 请求这类呼叫。 |
| 本地发起的环境查看呼叫 | 表 9.3.2.7-34：`allow-request-locally-initiated-ambient-viewing` | `true` 获准、`false` 未获准按所引 TS 24.281 请求这类呼叫。 |

两个字段均可选，分别列在 `ruleset/rule/actions/anyExt` 下，不是 `actions` 的直接子元素。Schema 的全局声明均为 `xs:boolean`，无 `default` 或 `fixed`；两表均未规定缺项值。表前分别对应 TS 24.483 §13.2.87A1 `AllowedRemoteInitiatedAmbientViewing` 和 §13.2.87A2 `AllowedLocallyInitiatedAmbientViewing`。

有一项许可不能推出另一项；许可也不说明已接通或已收到媒体。本页不补 TS 24.281 的呼叫过程。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§9.3.2.1 第 11(b)(xxxiv)(A)/(B) 项、§9.3.2.3、§9.3.2.7 表 9.3.2.7-33 与 9.3.2.7-34。
