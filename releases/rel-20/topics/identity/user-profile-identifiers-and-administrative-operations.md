# 业务管理员能改用户档的哪些标识？能对用户档做哪些操作？

管理员既能维护**一份用户档上的标识信息**，也能管理**这份用户档本身**。两项都是 MCX 业务须向 MCX 业务管理员提供的机制。

| 对象 | 管理员能做什么 |
|---|---|
| 业务用户档的标识信息（R-5.17-005） | 指定和修改。名称（name）、标识符（identifier）、别名（alias）是例子，不表示三项都得填。这不是在改业务组的名称。 |
| 业务用户档本身（R-5.17-007） | 创建、修改、删除、暂停。条文把删除和暂停分开列，没规定暂停后的恢复流程，也没有说暂停用户档就会删除用户账号或移除组成员资格。 |

若问哪些用户档在管理员的权限范围内，每名用户至少关联几份，或终端须支持几份，查[业务用户档的关联和管理](service-user-profile-provisioning-and-management.md)。若要改的是组标识，查[业务组的标识管理](../groups/service-group-administration.md)。

**依据：**[3GPP TS 22.280 V20.2.0（Release 20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip)。第 5 章列出在网与离网共用的业务要求（印刷页 12）。§5.17 从页 28 开始，本主题的正文要求在页 29。R-5.17-005 和 R-5.17-007 在规范性表 A.1（MCPTT，页 71）、B.1（MCVideo，页 82）、C.1（MCData，页 93）中均有直接列项。[结构化记录](user-profile-identifiers-and-administrative-operations.json)
