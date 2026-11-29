# MCPTT 用户档：查询组归属、请求变更和建议归属分别看什么？

读提出查询、请求或建议的用户所适用的 MCPTT 用户配置档。三个字段各管一项。A 获准查询 B 已归属的组，不能据此认定 A 可以请求变更 B 的归属，也不能认定 A 可以向 B 建议归属。

| A 想做什么 | 读取的字段 | TS 24.484 V20.1.0 |
| --- | --- | --- |
| 请求取得一个指定 MCPTT 用户已归属的 MCPTT 组列表 | `allow-request-affiliated-groups` | 表 8.3.2.7-24 |
| 请求让一个或多个指定 MCPTT 用户归属到一个或多个指定 MCPTT 组，或取消对指定组的归属 | `allow-request-to-affiliate-other-users` | 表 8.3.2.7-25 |
| 向一个或多个指定 MCPTT 用户建议归属到一个或多个指定 MCPTT 组 | `allow-recommend-to-affiliate-other-users` | 表 8.3.2.7-26 |

每张表的 `true` 表示获准提出该项查询、请求或建议，`false` 表示未获该项许可。建议表只写建议归属，没有建议取消归属的授权。只有表 -26 的两行点名**为作出建议的用户执行始发参与 MCPTT 功能的服务器**；表 -24、-25 只说明该用户有没有权限，未点名服务器功能。表 -24 的 `false` 行原印 `the a specified`，表 -26 的 `false` 行原印 `tospecified`。两处都在说明文字内，不改变目标用户的限定或 XML 字段名。

表中的许可不等于一次查询已返回列表、请求已使目标归属变更、建议已送达或目标用户已采纳。查[用户档中的隐式和获准归属名单](mcptt-user-profile-group-affiliation-lists.md)或[自动归属规则](mcptt-user-profile-affiliation-rules.md)时，按各自的字段读。查 MCData 时走[该业务自己的三项许可](mcdata-user-profile-affiliation-request-permissions.md)，不能用同名字段补齐 MCPTT 表的角色说明。

## 字段没填，能当 false 吗？

§8.3.2.1 第 11(b)(xxiv)–(xxvi) 项将三者列为 `ruleset/rule/actions` 可直接包含的子元素，不放在 `OnNetwork` 名单或 `anyExt` 中。§8.3.2.3 分别全局声明为 `xs:boolean`，无 `default` 或 `fixed`。三张取值表也没给缺项的业务默认值。分开记显式 `true`、显式 `false` 和未填写，不能拿另一项的值补缺。

附录 A.2.1 表 A.2.1-1 的 HTTP PUT 与 A.2.2 表 A.2.2-14 的 HTTP 200 (OK) 响应，示例都显式填写「查询 `true`、变更请求 `false`、建议 `false`」。这是两份用户档示例的取值，不是缺项行为或实际组归属结果。

## 为什么在管理对象里找不到？

§8.3.2.7 的三处表前说明均说对应字段未出现在 TS 24.483 [4] 所指定的管理对象里。表 -24 泛称用户配置档管理对象，表 -25、-26 明称 MCPTT 用户配置档管理对象。这里核对的是 TS 24.484 的说明及 XML 定义；管理对象不列字段，不能据此认定 TS 24.484 用户档没有这些字段，或认定用户没有相应许可。

依据：[3GPP TS 24.484 V20.1.0（Release 20，Stage 3）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-affiliation-request-permissions.json)
