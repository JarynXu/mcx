# 查询组信息：查组成员，还是查已归属的组成员？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.2.2.16–10.2.2.17：在网组管理客户端向组管理服务器查询指定组，服务器按查询类型返回名单。

## 请求的三个必填项：谁查、查哪个组、查哪份名单

组管理客户端向组管理服务器发起组信息查询。

MC service ID 是执行查询的 MC 业务用户的标识，不是要查某个成员的标识。MC service group ID 标识被查的组。Query type 区分查组成员关系（membership）还是查已归属的组成员（affiliated group members）。三项都必须提供。（§10.2.2.16；10.2.2.16-1、MC service ID、MC service group ID、Query type）

## 查询结果是名单，不是操作成功或失败状态

组管理服务器向组管理客户端返回查询响应。

查询用户的业务 ID、目标业务组 ID、查询类型和查询结果（Query result）都必填。结果取决于查询类型：查成员关系返回该组成员名单；查归属返回已归属该组的成员名单。例如，某人是组成员但未归属该组，就属于前一种名单，不属于后一种。（§10.2.2.17；10.2.2.17-1、MC service ID、MC service group ID、Query type、Query result）

## 适用边界

这是一次查询的请求与响应，不是向 MC 业务服务器订阅后续归属变化。两张表给出信息元素，不定义消息编码、名单更新周期或成员记录的字段格式。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [跟踪后续变化：组管理服务器向 MC 业务服务器订阅动态数据](group-management-server-dynamic-data-subscription.md)
- [Stage 1：已归属成员名册的用户标识与功能别名要求](affiliated-member-roster-and-functional-aliases.md)
- [删除业务组：怎样判断组已不存在，谁接收删除通知？](group-deletion-request-result-and-recipients.md)
- [增删组成员：谁收到受影响用户的 ID 列表？](group-membership-update-and-recipient-specific-notifications.md)
