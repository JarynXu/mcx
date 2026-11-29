# MCData 用户档：查询、请求变更和建议组归属的权限

读发起人 A 的 MCData 用户配置档。下面三项告诉**为 A 执行始发参与 MCData 功能的服务器（O-PF）**，A 有没有对应的授权。三项操作都涉及指定的目标用户。判断 A 的权限，不能用目标用户的档代替 A 的档。

| A 想做什么 | 在适用规则里读哪个字段 | TS 24.484 V20.1.0 |
| --- | --- | --- |
| 请求取得一个指定 MCData 用户已归属的 MCData 组列表 | `allow-request-affiliated-groups` | 表 10.3.2.7-5 |
| 请求让指定 MCData 用户归属到指定的 MCData 组，或取消对指定组的归属。用户和组都可为一个或多个 | `allow-request-to-affiliate-other-users` | 表 10.3.2.7-6 |
| 向指定 MCData 用户建议归属到指定的 MCData 组。用户和组都可为一个或多个 | `allow-recommend-to-affiliate-other-users` | 表 10.3.2.7-7 |

每一项的 `true` 都表示该项获授权，`false` 表示该项未获授权。只知道查询项是 `true`，不能据此认定 A 有权请求变更或提出建议。变更请求表写了归属和取消归属，建议表只写建议归属，不提供建议取消归属的授权。表 10.3.2.7-5 的 `false` 行原印 `the a specified`，仍指给定目标用户的归属列表。

## 字段在哪？没写怎么算？

§10.3.2.1 第 11(b)(v)、(vi)、(vii) 项把三个字段列为 `ruleset/rule/actions` 可直接包含的子元素。它们不在 `OnNetwork` 名单或 `anyExt` 里。§10.3.2.3 分别全局声明为 `xs:boolean`，未设 `default` 或 `fixed`。三张表没有规定缺项的取值，也没有规定用另一项的值补缺。没写与写了 `false` 要分开记录。

## 管理对象没这个字段，不等于用户档没这个字段

§10.3.2.7 的表前说明指向 TS 24.483 [4]：表 -5 说该项未出现在所指的用户配置档管理对象，表 -6 和 -7 明称 MCData 用户配置档管理对象。上文的 XML 结构、声明和取值则来自 TS 24.484 自己的 MCData 用户档。管理对象没列出这些字段，不等于该用户未获授权。

这三张表不能证明请求已被发送或接受、列表已返回、组归属已变更或目标用户采纳了建议。若查[改选目标用户的已选组](mcdata-user-profile-presence-and-remote-group-change.md)、[自动归属触发](mcvideo-mcdata-user-profile-affiliation-rules.md)或[隐式归属名单](mcvideo-mcdata-user-profile-affiliation-counts-and-implicit-lists.md)，按各自的字段读。

依据：[3GPP TS 24.484 V20.1.0（Release 20，Stage 3）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源记录](../../sources.json) · [结构化记录](mcdata-user-profile-affiliation-request-permissions.json)
