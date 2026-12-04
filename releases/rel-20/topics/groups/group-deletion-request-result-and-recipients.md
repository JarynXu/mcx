# 删除业务组：怎样判断组已不存在，谁接收删除通知？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.2.2.21–10.2.2.23：在网组管理中的业务组删除请求、响应与通知。

## 请求用组 ID 指定要删除的组

组管理客户端向组管理服务器请求删除一个 MC 业务组。

请求表只列 MC service group ID，必填，值是待删除组的 ID。收到请求不表示组已删除。（§10.2.2.21；10.2.2.21-1、信息流方向）

## 响应成功表示组已不存在；失败表示没有删除

组管理服务器向请求方的组管理客户端返回删除响应。

响应必须带请求删除的组 ID 和结果（Result）。成功表示该组已不存在；失败表示没有删除该组。授权失败是表中给的例子，不是唯一的失败原因。（§10.2.2.22；10.2.2.22-1、MC service group ID、Result）

## 通知发给 MC 业务服务器，也发给组成员的组管理客户端

组管理服务器发出组删除通知。

接收方包括 MC 业务服务器和该组成员所用的组管理客户端。原文按组成员身份（membership）确定客户端范围，没有把范围缩小为当前已归属（affiliated）的成员。通知表只列已删除组的 MC 业务组 ID，必填，不带成员名单或操作结果。（§10.2.2.23；信息流方向及客户端范围、10.2.2.23-1）

## 适用边界

删除业务组（Group deletion）与拆除按组重组形成的临时组（Group regroup teardown）是不同的信息流。这三张表不规定通知的确认方式；删除成功不等于每个接收方都已收到通知。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [比较拆除临时组的请求和响应](regroup-and-teardown-client-server-flows.md)
- [比较拆除临时组的通知及其响应](regroup-teardown-notification-and-response.md)
- [查询组信息：查组成员，还是查已归属的组成员？](group-information-query-membership-or-affiliation.md)
- [增删组成员：谁收到受影响用户的 ID 列表？](group-membership-update-and-recipient-specific-notifications.md)
