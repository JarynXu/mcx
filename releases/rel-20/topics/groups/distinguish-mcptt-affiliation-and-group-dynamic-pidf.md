# MCPTT 的 PIDF 正文有哪三种用途？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.3.1.1 是组归属相关编码的入口。读到 `application/pidf+xml` 时，先问两件事：信息是按用户还是按组组织的？描述的是归属，还是组动态数据？

## 扩展的是 RFC 3863 的 PIDF 正文

需要判断 MCPTT 使用的正文类型，以及它和基础规范的关系。

§9.3.1 描述对 IETF RFC 3863 所规定的 `application/pidf+xml` 消息正文的扩展。三种用途共用这个 MIME 类型；不能只凭类型名判断正文表达哪一种信息。（§9.3.1.1；引导句与三个列表项；内引 IETF RFC 3863 [52]）

## 归属信息有两个视角：按用户，或按组

流程说明这份 PIDF 正文承载归属信息。

原文把逐用户归属信息（per-user affiliation information）和逐组归属信息（per-group affiliation information）列为不同用途。因此“描述归属”还不足以选定读法，需要再看流程指定的是用户视角还是组视角。（§9.3.1.1；列表第 1、2 项）

## 按组不一定是查归属，也可能是查动态数据

流程说明这份 PIDF 正文按组提供信息。

第三种用途是逐组动态数据信息（per-group dynamic data information）。它和逐组归属信息虽都按组组织，却是原文分列的两项；不能因为目标是一个组就把动态数据当成归属报告。（§9.3.1.1；列表第 2、3 项）

## 适用边界

本条只列用途，没有定义各用途的 XML 元素、属性或基数，也没有规定某条 SIP 消息应当发送给谁。查正文语法看 §9.3.1.2；查发送方、接收方和触发条件看相应流程。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [逐用户归属：为用户服务的服务器怎样选取客户端和组条目？](serving-server-notifies-per-user-mcptt-group-affiliation.md)
- [逐组归属：组所属服务器怎样选取订阅者在组内的用户条目？](group-owner-notifies-per-group-affiliation-for-subscribing-user.md)
- [逐组动态数据：客户端怎样订阅，怎样读取 NOTIFY 正文？](subscribe-to-mcptt-group-dynamic-data.md)
- [查逐组动态数据在 NOTIFY 中如何构造](group-owner-notifies-per-group-dynamic-data.md)
