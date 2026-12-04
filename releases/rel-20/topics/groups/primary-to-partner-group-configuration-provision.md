# 主系统把组配置交给伙伴：请求带什么，伙伴的结果指什么？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.2.2.24–10.2.2.25。在网组管理中，业务组的主 MC 系统把该组的配置提供给伙伴 MC 系统。两端都是组管理服务器。

## 主系统发给伙伴：组 ID 和该组的配置都必填

业务组所在的主 MC 系统的组管理服务器向该组的伙伴 MC 系统的组管理服务器发送组信息提供请求（Group information provision request）。

请求表列两项，均为必填：MC service group ID 标识组，MC service group configuration information 携带该组的配置信息。只给一个组 ID 不是这张表定义的提供请求。（§10.2.2.24；10.2.2.24-1、信息流方向）

## 伙伴回给主系统：组 ID 和一个处理结果

伙伴 MC 系统的组管理服务器回复该组的主 MC 系统的组管理服务器。

响应必须带组 ID 和 Result。Result 表示伙伴对该组配置的接收、修改和存储成功还是失败，不只是消息收讫。表内只有一个结果字段，没有为这三项分别列出结果，也未给出失败发生在哪一步。（§10.2.2.25；10.2.2.25-1、信息流方向、Result）

## 适用边界

这里提供的是组配置，不是组成组名单或动态归属状态。这两张表不规定伙伴按什么规则修改配置，也不说明终端是否已经采用该配置。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [另一种场景：授权用户提交组配置，客户端取回配置](group-configuration-store-and-retrieve.md)
- [区分组配置与组的动态数据](group-configuration-and-dynamic-data.md)
- [跨系统订阅组信息：谁发起订阅，哪条消息携带组配置？](partner-group-information-subscription-and-notifications.md)
- [伙伴系统向主系统取组配置：什么时候必须给配置，什么时候必须给失败原因？](partner-requests-group-configuration-from-primary.md)
