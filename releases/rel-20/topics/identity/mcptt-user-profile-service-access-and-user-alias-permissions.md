# MCPTT 用户档：管理用户、管理终端和管理用户别名的三项许可

TS 24.484 V20.1.0，Rel-20 Stage 3，MCPTT 用户配置档。表 4–6 分别说明三项本地授权，授权主体都是该配置档对应的 MCPTT 用户。表 4 的对象是其他 MCPTT 用户，表 5 的对象是其他 MCPTT UE。

| 字段与值表 | 本地授权范围 | TS 24.483 对照 |
| --- | --- | --- |
| `allow-enable-disable-user`（表 4） | 启用或停用其他 MCPTT 用户接收 MCPTT 服务的权限。 | 元素未出现在所引 TS 24.483 的 MCPTT 用户档配置管理对象中。 |
| `allow-enable-disable-UE`（表 5） | 启用或停用其他 MCPTT UE 接收 MCPTT 服务的权限。 | 元素未出现在所引 TS 24.483 的 MCPTT 用户档配置管理对象中。 |
| `allow-create-delete-user-alias`（表 6） | 创建或删除 MCPTT 用户及其关联用户档的别名，不是创建或删除用户或用户档本身。 | 对应 TS 24.483 §5.2.9 的 AuthorisedAlias。 |

每行的 `true` 表示有该行授权，`false` 表示没有该行授权。表 4 的对象是其他用户，表 5 的对象是其他 UE。表 6 说的是用户及关联用户档的别名，不是功能别名的激活或业务授权。

§8.3.2.1 第 11(b)(iv)–(vi) 项列为 ruleset/rule/actions 可含的子元素。§8.3.2.3 相应声明为全局 xs:boolean，无 default 或 fixed。表 4–6 未给元素缺项值；不能把缺项等作 false。

不将本地授权当作实际停用、恢复、创建或删除的证据。三表未规定授权如何下发、何种协议操作、目标识别算法或其他 MCX 业务结果。

依据：[TS 24.484 V20.1.0 官方原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§8.3.2.1/.3/.7，表 8.3.2.7-4 至 -6。
