# MCX 业务用户 ID 与别名：谁能改，终端能显示什么？

**创建和删除、分配、显示是三个动作。** TS 22.280 V20.2.0 第 5 章是在网、离网共用要求（印刷页 12），§5.7 的三项在页 21。

- **创建或删除（R-5.7-001）。** MCX 业务须提供机制，让获授权方为一个 MCX 用户及其关联的 MCX 业务用户档创建和删除别名。该条没有给获授权方名单，不能据此认为用户本人默认可改。
- **分配与关联（R-5.7-002）。** MCX 业务须提供机制，使每个 MCX 业务用户 ID 能关联一个由 MCX 业务管理员分配的字母数字别名，长度至少为 **Nc3**。这不等于每个 ID 已经分配了别名。
- **可配置显示（R-5.7-003）。** 所有终端须具备这种能力。显示对象包括 **MCX 业务用户 ID 本身**，以及分别与 **MCX 业务用户 ID、选定的 MCX 业务组、任务关键组织名称**关联的别名。印刷页 21 的原文结构是 “aliases associated with …, with …, and with …”，不另加单独显示组或组织名称的要求。条款未指定默认显示或是否同屏。

## Nc3 是最小长度，不是给定的数值

资料性附录 E 的表 E.1（印刷页 102）把 Nc3 定义为字母数字标识（Alias ID）的最小长度。§5.7 和该行没有给出 Nc3 的数值。不能把后缀 3 当成三字符，也不能把另一个规范中[业务配置的 N3 字段](mcptt-mcvideo-minimum-alias-length-config.md)直接写成这里的数值或关系。

规范性表 A.1（MCPTT，印刷页 70）、B.1（MCVideo，页 81）和 C.1（MCData，页 92）均直接列出这三项。E.1 是变量说明，不是适用表。

要查[用户档别名条目修改权限](user-profile-alias-entry-access-and-collection-subscription.md)或[功能别名的使用与来去电许可](mcptt-mcvideo-user-profile-functional-alias-call-directions.md)，读相应的 Stage 3 条款，不从本页的一般别名规则套用。这里也不规定别名的唯一性、具体存储或界面布局。

依据：[3GPP TS 22.280 V20.2.0（Release 20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) §5.7 与附录 E 表 E.1 · [来源记录](../../sources.json) · [结构化记录](mcx-service-user-id-aliases.json)
