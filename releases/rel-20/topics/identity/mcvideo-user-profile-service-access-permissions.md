# MCVideo 用户档：管理其他用户或终端接收服务的权限

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCVideo 用户配置档。 两项许可都属于该配置档对应的 MCVideo 用户。差别是他能管理谁接收 MCVideo 服务。

| 字段 | 本地授权的作用对象 |
| --- | --- |
| `allow-enable-disable-user`（表 4） | 启用或停用其他 MCVideo 用户接收 MCVideo 服务。 |
| `allow-enable-disable-UE`（表 5） | 启用或停用其他 MCVideo UE 接收 MCVideo 服务。 |

两表的 `true` 表示该 MCVideo 用户已获对应本地授权，`false` 表示未获。配置值不表示启用或停用已经发生。规则的 `actions` 可直接带这两个布尔元素；Schema 和两张表均未给出缺项默认。表前说明指出，这两个元素都不在所引 TS 24.483 的 MCVideo 用户配置档配置管理对象里。

查[在网与私呼可用性](mcvideo-user-profile-presence-and-private-call-availability.md)或[MCPTT 的对应许可](mcptt-user-profile-service-access-and-user-alias-permissions.md)，各按其业务定义。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)；§9.3.2.1 第 11(b)(iv)–(v) 项、§9.3.2.3 和 §9.3.2.7 表 9.3.2.7-4、-5。
