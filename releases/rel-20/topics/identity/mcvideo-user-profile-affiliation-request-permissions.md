# MCVideo 用户档：查组归属、请求变更与建议归属的权限

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCVideo 用户配置档。三表都面向为该 MCVideo 用户执行始发参与功能的 MCVideo 服务器。 每个字段的 `true` 表示该用户获准做对应操作，`false` 表示未获准。表 23 的请求包括归属和解除，表 24 的建议只写归属。

| 配置字段 | 用户获准做什么 |
| --- | --- |
| `allow-request-affiliated-groups`（表 22） | 请求取得一个指定 MCVideo 用户已归属的 MCVideo 组列表。 |
| `allow-request-to-affiliate-other-users`（表 23） | 请求让指定 MCVideo 用户归属到指定 MCVideo 组，或解除对指定组的归属。 |
| `allow-recommend-to-affiliate-other-users`（表 24） | 建议指定 MCVideo 用户归属到指定 MCVideo 组。 |

后两项可涉及一个或多个指定用户、一个或多个指定组。配置未写这些元素时，不套用 `false`：三张取值表没给业务默认，XML 声明也没有默认值。它们是规则 `actions` 可直接包含的布尔元素。各表前说明，这三项都不在所引 TS 24.483 的用户配置档配置管理对象中。

许可不证明查询得到了列表、请求使谁加入或离开某个组，也不证明有人采纳了建议。[MCPTT 的对应字段](mcptt-user-profile-affiliation-request-permissions.md)和 [MCData 的对应字段](mcdata-user-profile-affiliation-request-permissions.md)各按自己的表读。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)；§9.3.2.1 第 11(b)(xxiii)–(xxv) 项、§9.3.2.3、§9.3.2.7 表 9.3.2.7-22 至 -24。
