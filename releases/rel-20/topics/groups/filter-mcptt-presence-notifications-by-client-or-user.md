# 同一个 presence 过滤表达式，怎样选一台客户端，怎样选一个用户？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9.3.2.1–.2。逐客户端和逐用户两种过滤器的表达式形状相同，区别在于用什么标识匹配 PIDF 的 tuple。

## 过滤器说明想收到什么，不是归属数据本身

需要判别 `application/simple-filter+xml` 正文的作用。

§9.3.2 扩展 RFC 4661 定义的过滤正文，用于限定 presence 通知中的信息。原文分三种：按客户端、按用户，以及按组限定动态数据。前两种的语法如下。（§9.3.2.1；引导段：RFC 4661 [63]；第二段：三种通知内容限制）

## 两种过滤器都要声明两组前缀，即使选择表达式只写了 pidf

按 §9.3.2.2 构造逐客户端或逐用户过滤正文。

根元素是 `<filter-set>`。它的子元素 `<ns-bindings>` 内须有两项 `<ns-binding>`：一项的 `prefix` 是 `pidf`，`urn` 是 `urn:ietf:params:xml:ns:pidf`；另一项的 `prefix` 是 `mcpttPI10`，`urn` 是 `urn:3gpp:ns:mcpttPresInfo:1.0`。这里绑定的是前缀和命名空间，不能把 `pidf` 的绑定当成 `<filter-set>` 自身的命名空间声明。（§9.3.2.2；逐客户端、逐用户两段：引导句与步骤 1)–4)；所用选择表达式见各自 7)B)）

## filter 带自己的 id，不带 uri 或 domain；include 不带 type

在上述任一种过滤正文中构造过滤条件。

在 `<filter-set>` 下写 `<filter>`，其 `id` 按 RFC 4661 构造，不包含 `uri`、`domain` 属性。在 `<filter>` 下写 `<what>`，在 `<what>` 下写 `<include>`；`<include>` 不包含 `type` 属性。此处的 `filter/@id` 标识过滤器；选择哪个 PIDF 条目由 include 中的表达式决定。（§9.3.2.2；逐客户端、逐用户两段：步骤 5)A)–C)、6)、7)A)–B)）

## 路径不变：按客户端填 MCPTT client ID，按用户填 MCPTT ID

为逐客户端或逐用户过滤器填写 `<include>` 的文本值。

把前缀字符串 `//pidf:presence/pidf:tuple[@id="`、实际标识和结尾字符串 `"]` 顺次拼接。逐客户端时，标识用 MCPTT client ID；逐用户时，用用户的 MCPTT ID。两者比较的都是 `tuple/@id`，不是 `presence/@entity`，也不是 `filter/@id`。（§9.3.2.2；逐客户端段 7)B)：MCPTT client ID；逐用户段 7)B)：MCPTT ID）

## 适用边界

这是 presence 事件通知内容的过滤语法，不是授权规则，也不决定订阅是否成功。逐组动态数据是第三种用途，不套用这里的两种 tuple 选择方式。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [在 SIP SUBSCRIBE 中，查本人在这台客户端上的归属时，哪里要带客户端过滤器？](mcptt-client-determines-user-group-affiliation.md)
- [在组所属服务器，接收逐用户归属订阅时，过滤器中的用户 ID 和哪个字段对照？](group-owner-receives-per-user-affiliation-subscription.md)
- [区分过滤器和被过滤的正文：MCPTT 的 PIDF 正文有哪三种用途？](distinguish-mcptt-affiliation-and-group-dynamic-pidf.md)
- [查逐组动态数据过滤器的并列选择项](select-mcptt-group-dynamic-data-with-presence-filter.md)
