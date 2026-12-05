# 组动态数据有变：组所属服务器通知谁，NOTIFY 正文必须带什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.3.10：组所属 MCPTT 服务器把所服务组的动态数据变化通知给订阅者。组 ID 确定报告哪个组，用户的 MCPTT ID 确定通知谁。

## 用组 ID 选记录，用用户 ID 识别订阅者

服务器要把所服务组的动态数据变化通知给 handled MCPTT ID 标识的订阅者。

服务器须从 §9.2.2.3.2 的组信息列表中选取一条记录：其组 ID 等于本次所服务组 ID（served MCPTT group ID）。这里用于选组的不是订阅者 ID。（§9.2.2.3.10；引导段、1)a)–b)）

## 逐组动态数据的 PIDF 正文必须带 XML 到期属性

服务器已选定所服务组的记录，准备生成通知正文。

服务器须依 §9.3.1 生成表示逐组动态数据的 `application/pidf+xml` 正文，并在 `<affiliation>` 元素上包含 `expires` 属性。这里要求的是 XML 属性，不是 SIP 的 `Expires` 头字段。（§9.2.2.3.10；2) 及 2)a)；内引 §9.3.1）

## 把生成的正文放入该订阅的 SIP NOTIFY

服务器已为逐组动态数据通知生成 PIDF 正文。

服务器须按 TS 24.229 和 RFC 6665 针对该订阅发送 SIP NOTIFY，并在请求中携带刚生成的逐组动态数据正文。（§9.2.2.3.10；3)，两句）

## 接收订阅与发送通知两处的条款号并不对称

要从 NOTIFY 反查订阅建立流程时，须区分本版原文的两个指向。

本条步骤 3 把发送对象写成「§9.2.2.3.8 创建的订阅」。但 §9.2.2.3.8 讲归属资格检查；接收组动态数据 SUBSCRIBE 的是 §9.2.2.3.9，其末句又指向本条。这里保留原文差异，不把 .8 擅改为 .9。（§9.2.2.3.10；3) 首句的 §9.2.2.3.8 引用；对照 §9.2.2.3.8 标题及 §9.2.2.3.9 标题、末句）

## 适用边界

这里报告逐组动态数据，不是另一个流程（§9.2.2.3.5）中的逐组归属信息。本条不列举哪些事件触发变化，也不规定 expires 的取值。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从客户端看：怎样订阅组动态数据，Expires 为 0 表示什么？](subscribe-to-mcptt-group-dynamic-data.md)
- [从转发方看：非本端组的动态数据订阅发给谁？](forward-mcptt-group-dynamic-data-subscription-to-controlling-function.md)
- [对照另一种 NOTIFY：逐组归属信息为何还要在组内选择用户？](group-owner-notifies-per-group-affiliation-for-subscribing-user.md)
- [查组所属服务器怎样接收组动态数据订阅](group-owner-receives-group-dynamic-data-subscription.md)
- [看 PIDF 扩展的三类用途](distinguish-mcptt-affiliation-and-group-dynamic-pidf.md)
