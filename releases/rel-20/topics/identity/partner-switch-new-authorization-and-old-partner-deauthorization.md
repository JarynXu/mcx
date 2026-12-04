# 从伙伴 B 改迁伙伴 C：谁通知主系统，谁处理旧伙伴的撤权？

Rel-20 TS 23.280 V20.5.1（Stage 2）§10.6.3.3.2.2：A 是用户的主系统，B 是迁出的伙伴，C 是迁入的伙伴；用户已在 C 的 MC 业务服务器成功完成 MC 业务授权。

## 先看授权发生在哪里

用户从伙伴 B 迁往伙伴 C，而不是返回主系统 A。

本流程的前提是用户已在 C 成功完成 MC 业务授权。步骤 2 引用的是另一流程的步骤 1–4，不是把“先在 A 完成授权”也带过来。（§10.6.3.3.2.2；Pre-conditions；图 10.6.3.3.2.2-1 的步骤 2 引用范围）

## C 把授权成功通知发给 A，不是发给 B

满足前提后，进入步骤 1。

C 的 MC 业务服务器发送 MC 业务授权通知（MC service authorization notification），通知该用户的主系统 A。图中的箭头依次为 C 业务服务器 → C 网关 → A 网关 → A 业务服务器。（§10.6.3.3.2.2；步骤 1；图 10.6.3.3.2.2-1 的发送方、网关和接收方）

## A 对原伙伴 B 发起迁移撤权

步骤 2 针对用户迁出的伙伴 B。

本图在步骤 2 只画了一个引用框。按其指向的图 10.6.3.3.2.1-1 步骤 1–4，A 的 MC 业务服务器发出迁移业务撤权通知，B 的 MC 业务服务器收到后更新该用户的相关存储信息（如业务 ID 映射）。这不是 C 再向 B 发送授权成功通知。（§10.6.3.3.2.2；步骤 2；图 10.6.3.3.2.2-1 的引用框，指向图 10.6.3.3.2.1-1 步骤 1–4）

## 适用边界

本节没有给出 B 停止提供业务的时点、撤权回执或进行中媒体是否连续；C 的授权成功通知不是 B 已撤权的证明。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [查消息字段：业务授权成功通知与迁移撤权通知各自携带什么？](partner-migration-authorization-ids-and-notifications.md)
- [区别于主系统身份认证、SIP 注册和互连业务授权](primary-mc-user-authentication-registration-and-interconnection-authorization.md)
- [迁入伙伴 MC 系统：两侧各查什么，何时能按迁移记录重定向通信？](partner-migration-authorization-checks-records-and-service-notice.md)
- [迁移用户返回主系统：谁通知原伙伴，伙伴怎么处理已存信息](return-to-primary-migration-deauthorization.md)
