# MCVideo 用户档：查询与接管另一名用户的功能别名

依据 TS 24.484 V20.1.0（Rel-20，Stage 3）。要查用户有没有这两项许可，看提出查询或接管的那个人的 MCVideo 用户档。两个字段指示为该用户执行参与 MCVideo 功能的服务器，不是用被查询者或原激活者的用户档判断许可。

| 动作 | 用户档字段 | 表中如何读 |
| --- | --- | --- |
| 查询 | 表 35：`allow-query-functional-alias-other-user` | `true` 表示获准按所引 TS 24.281 查询另一名 MCVideo 用户激活的功能别名，`false` 表示未获准。查的是已激活的别名，不是配置里的全部别名。 |
| 接管 | 表 36：`allow-takeover-functional-alias-other-user` | `true` 表示获准按所引 TS 24.281 接管另一名 MCVideo 用户先前激活的功能别名，`false` 表示未获准。获准不等于已经接管。 |

查询许可不授予接管许可，也不表示已经查到数据。用户档的接管字段也不是[业务配置中单个别名的 `allow-takeover`](mcvideo-on-network-functional-alias-config.md)，两处配置判断的对象不同。

两个可选元素都在 `ruleset/rule/actions/anyExt` 下，不是 `actions` 的直接子元素。Schema 全局声明均为 `xs:boolean`，未写 `default` 或 `fixed`；两表都没规定缺项值。表前分别对应 TS 24.483 §13.2.87A8 的 `AllowedQueryFunctionalAliasOtherUser` 和 §13.2.87A9 的 `AllowedTakeoverFunctionalAliasOtherUser`。本页不从所引 TS 24.281 补查询或接管程序。

[Stage 1 的别名查询要求](functional-alias-interrogation-and-authorization.md)另述服务需求，不替代用户档字段。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§9.3.2.1 第 11(b)(xxxiv)(C) 和 (D) 项、§9.3.2.3、§9.3.2.7 表 9.3.2.7-35 和 9.3.2.7-36。
