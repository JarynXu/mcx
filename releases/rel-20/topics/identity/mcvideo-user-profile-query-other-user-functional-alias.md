# MCVideo 用户档：查询另一名用户已激活的功能别名

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCVideo 用户配置档。 `allow-query-functional-alias-other-user` 由为查询者提供参与 MCVideo 功能的服务器读取。表 35 的 `true` 表示查询者获准按所引 TS 24.281 查询另一名 MCVideo 用户已激活的功能别名；`false` 表示未获准。这里查的是已激活的别名，不是配置里的全部别名。授权不表示已经返回数据，也不授权接管。

字段在 `ruleset/rule/actions/anyExt` 下，不是 `actions` 的直接子元素。Schema 的全局声明是 `xs:boolean`，未写 `default` 或 `fixed`；表 35 也没规定不写该字段时的值。表前对应 TS 24.483 §13.2.87A8 的 `AllowedQueryFunctionalAliasOtherUser`。

[MCVideo 在网别名业务配置](mcvideo-on-network-functional-alias-config.md)说明别名条目和上限；[Stage 1 的别名查询要求](functional-alias-interrogation-and-authorization.md)另述服务要求，不替代这项用户档字段。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§9.3.2.1 第 11(b)(xxxiv)(C) 项、§9.3.2.3、§9.3.2.7 表 9.3.2.7-35。
