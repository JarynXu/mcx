# MCData 用户档：查询与接管另一名用户的功能别名

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCData 用户配置档。 查提出查询或接管请求的人的用户档。这两个字段都指示为请求者执行**参与 MCData 功能**的服务器。

| 用户档字段 | `true` | `false` |
| --- | --- | --- |
| 表 10.3.2.7-18：`allow-query-functional-alias-other-user` | 获准按所引 TS 24.282 查询另一名 MCData 用户激活的功能别名。 | 未获准查询。 |
| 表 10.3.2.7-19：`allow-takeover-functional-alias-other-user` | 获准按所引 TS 24.282 接管另一名 MCData 用户先前激活的功能别名。 | 未获准接管。 |

两字段均可选，在 `ruleset/rule/actions/anyExt` 内，不是 `actions` 的直接子元素。Schema 的全局声明均为 `xs:boolean`，未写 `default` 或 `fixed`；两表均未规定缺项值。表前分别对应 TS 24.483 §10.2.97C `AllowedQueryFunctionalAliasOtherUser` 和 §10.2.97D `AllowedTakeoverFunctionalAliasOtherUser`。

查询许可不包含接管许可；两者都不是操作成功的证据。用户档授权也不能用[在网业务配置的别名条目](mcdata-on-network-functional-alias-config.md)代替。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§10.3.2.1 第 11(b)(xx)(A)/(B) 项、§10.3.2.3、§10.3.2.7 表 10.3.2.7-18 与 10.3.2.7-19。
