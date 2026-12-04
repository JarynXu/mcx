# 伙伴系统向主系统取组配置：什么时候必须给配置，什么时候必须给失败原因？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.2.2.26–10.2.2.27：在网跨系统组管理中，伙伴系统向该业务组的主系统请求组配置，两端都是组管理服务器。

## 请求只列目标组的 ID

伙伴 MC 系统的组管理服务器向该组的主 MC 系统的组管理服务器发出组信息请求。

请求表只有一个必填项：目标组的 MC 业务组 ID（MC service group ID）。该字段标识组，不是请求用户的业务 ID。（§10.2.2.26；10.2.2.26-1、信息流方向）

## 响应总带组 ID；能满足请求时必带配置，不能满足时必带原因

该业务组的主系统组管理服务器向伙伴系统组管理服务器返回响应。

MC 业务组 ID 必填。组配置（MC service group configuration information）和失败原因（Failure reason）在表中都标为 O，但各有条件：主系统组管理服务器能够满足请求时，必须带该组的配置信息（注 1）；不能满足请求时，必须带未能提供配置信息的原因（注 2）。（§10.2.2.27；10.2.2.27-1、信息流方向、注 1 和注 2）

## 适用边界

这是一次取配置，不是组管理客户端查询成员名单，也不是订阅后续变更。响应表没有独立的 Result 字段；两条表注规定何时必须带对应字段，未明文禁止另一字段出现。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [取名单而非取配置：组管理客户端如何查询成员或已归属成员](group-information-query-membership-or-affiliation.md)
- [另一种取配置：组管理客户端何时取回并保存组配置](group-configuration-store-and-retrieve.md)
- [跨系统订阅组信息：谁发起订阅，哪条消息携带组配置？](partner-group-information-subscription-and-notifications.md)
- [主系统把组配置交给伙伴：请求带什么，伙伴的结果指什么？](primary-to-partner-group-configuration-provision.md)
