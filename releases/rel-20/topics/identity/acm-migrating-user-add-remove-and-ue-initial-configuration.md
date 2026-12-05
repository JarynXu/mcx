# 跨系统准备用户迁移：添加、移除和更新终端初始配置各传什么？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.17.2.9–10.17.2.14。主系统与伙伴系统通过管理配置（ACM）客户端和服务器交换信息。表中 M 是必填，O 是可选；UE 指终端。

## 收件人不是迁移用户名单；请求与响应方向相反

三个请求先在主系统内从 ACM 客户端到 ACM 服务器，再到伙伴 ACM 服务器，最后到伙伴 ACM 客户端。三个响应逆向经过同一链路。

请求中，主系统发起人的 MC 业务 ID 必填，其功能别名可选；标识伙伴系统收件人的 MC 业务 ID 和功能别名各标为可选，但注释要求至少提供其中一个。迁移用户另列清单，不是这个收件人。响应中，伙伴系统处理请求或发出响应的用户 ID 必填，其别名可选；主系统接收响应的授权用户 ID 必填。（§10.17.2.9、§10.17.2.10、§10.17.2.11、§10.17.2.12、§10.17.2.13、§10.17.2.14；六表前的信息流说明、身份项；请求表中的收件人注释）

## 添加请求：迁移名单必填，紧急程度和预计服务时间可选

主系统请求伙伴系统为一名或多名迁移用户添加配置。

MC service ID list（M）列出迁移用户。Request category（O）可用高、中、低等通知标识提醒伙伴系统紧急程度；Request duration（O）可给出每名用户预计何时取得服务、持续多久。Additional Information（O）关联名单中的特定用户，可含标签、终端硬件标识、设备描述或用户能力。（§10.17.2.9；表 10.17.2.9-1：MC service ID list、Request category、Request duration、Additional Information）

## 添加响应：伙伴系统返回两套 ID，主系统保留映射

伙伴系统返回添加用户配置的结果。

两份 MC service ID list 均必填：第一份是迁移用户在主系统使用的 ID，第二份是伙伴系统为这些用户创建的对应 ID。主系统保留用户在伙伴系统所用 ID 的映射。用户配置档也必填，逐一对应第二份清单中的 ID；每份含接入伙伴系统所需的终端初始配置（表 A.6-1）和该用户迁移所需的有限信息。Response（M）给出添加请求的结果；本表未要求逐人返回成功或失败。（§10.17.2.10；表 10.17.2.10-1：两行 MC service ID list、MC service user profile、Response 及注释）

## 移除请求：指明要从迁移中移除的伙伴侧用户

主系统的授权用户发起移除请求。若用伙伴侧 MC 业务 ID 标识收件人，该项指伙伴系统中的授权用户。

MC service ID list（M）列出伙伴系统中请求从迁移中移除的用户；Additional information list（O）可逐人说明移除原因。请求移除的是这些用户的迁移配置，本表并未要求删除其主系统账户。（§10.17.2.11；表 10.17.2.11-1：发起人与收件人的身份项、MC service ID list、Additional information list）

## 移除响应：逐人报成功或失败，原因可选

伙伴系统的授权用户向主系统授权用户返回移除结果。

MC service ID list（M）列出此前请求移除的伙伴侧用户。Response（M）必须对清单中每名用户分别给出成功或失败，不是只报整批结果；Reason（O）可逐人补充说明。（§10.17.2.12；表 10.17.2.12-1：MC service ID list、Response、Reason）

## 更新请求：主系统用户 ID 对应初始配置，可选 UE 标签传空

伙伴系统准备迁移终端时，需要更新其 MC 业务 UE 初始配置。

主系统迁移用户的 MC 业务 ID 清单（M）与对应的初始配置数据（M）都要传；数据行指向表 A.6-1。注 2 要求把可选的 MC service UE label 作为空信息发送，不是把整个配置留空，也不是省略标签。原注写作 Annex 6，句末另有孤立的 “present.”；不据此增加填写条件。（§10.17.2.13；表 10.17.2.13-1：MC service ID list、MC service UE initial configuration data 及注 2）

## 更新响应：返回请求结果，表里没有要求回传配置清单

伙伴侧处理更新请求的用户向主系统的授权收件人返回响应。

除双方身份项外，表中只列 Result（M），即更新终端初始配置的结果。与移除响应不同，这张表没有迁移用户 ID 清单、逐人成功或失败字段，也没有要回传的初始配置。（§10.17.2.14；表 10.17.2.14-1：两行 MC service ID、Functional alias、Result）

## 适用边界

这六张表定义信息流，而不是报文编码、数据库存储结构或批量操作的事务规则。收到配置响应不能据此断定用户或终端已经迁移、注册或获得业务授权。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [先看端点：ACM 客户端与两端服务器之间分别是什么接口](acm-interconnection-reference-points.md)
- [再区分迁移授权：有伙伴侧 ID 与获得业务授权不是同一件事](partner-migration-authorization-ids-and-notifications.md)
- [区分添加迁移配置与修改已获准迁移用户的伙伴配置档。](partner-user-profile-and-recording-target-acm-updates.md)
