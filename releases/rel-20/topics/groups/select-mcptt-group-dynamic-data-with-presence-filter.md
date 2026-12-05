# 订阅 MCPTT 组动态数据：过滤器怎样指定想看的字段？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.3.2.2 的逐组动态数据分支。`application/simple-filter+xml` 告诉对端“想从 presence 通知中取哪些数据”；它不是返回这些值的 `application/pidf+xml` 正文。

## 根元素下声明两个前缀，两者不是同一个命名空间

UE 构造逐组动态数据的 presence 通知过滤条件。

按 RFC 4661 构造 `application/simple-filter+xml` 正文。根是 `<filter-set>`，其 `<ns-bindings>` 子元素中含两项 `<ns-binding>`。按本条写法，第一项的 `prefix` / `urn` 为 `pidf` / `urn:ietf:params:xml:ns:pidf`，第二项为 `mcpttPI10` / `urn:3gpp:ns:mcpttPresInfo:1.0`。声明了两项，不等于后面五个选取式都使用这两个前缀；本版列出的五项只使用 `pidf:`。（§9.3.2.2；逐组动态数据段引导句、1)–4) 及 7)B)a)–e)）

## 目标字段写在 include 的内容里，不写在 filter 的 uri 或 domain 上

在 `<filter-set>` 内描述要保留哪些组动态数据。

根下的 `<filter>` 带按 RFC 4661 构造的 `id`，不带 `uri`、`domain`。其 `<what>` 子元素下有一个或多个 `<include>`；每个 `<include>` 不带 `type` 属性，可按 UE 所需数据选用下列值之一。不要求一次列全五项。（§9.3.2.2；逐组动态数据段 5)A)–C)、6)、7)A)–B)）

## 问组状态，原文的路径落在 ModifiedBy 属性

UE 请求组状态。

对应取值是 `//pidf:presence/pidf:groupStatus/@pidf:ModifiedBy`。请求目的写的是组状态，所列路径末端写的是 `ModifiedBy` 属性，不是 `<groupStatus>` 元素的文本。（§9.3.2.2；逐组动态数据段 7)B)a)）

## 广播别名、重组别名和组呼进行中信息各有一条路径

UE 请求组的附加数据。

请求广播别名：`//pidf:presence/pidf:additionalData/@pidf:groupBroadcastAlias`。请求重组别名：`//pidf:presence/pidf:additionalData/@pidf:groupRegroupAlias`。请求组呼是否正在进行：`//pidf:presence/pidf:additionalData/@pidf:groupCallOngoing`。三条的终点都是属性；最后一个名字在本条拼作 `groupCallOngoing`。（§9.3.2.2；逐组动态数据段 7)B)b)–d)）

## 找全部已归属用户的 Contact 地址：保留 client 后的谓词

UE 请求全部已归属用户的 Contact 地址。

对应取值是 `//pidf:presence/pidf:tuple/pidf:status/pidf:affiliation/@pidf:client [@pidf:status="affiliated"]`。原文把方括号条件写在 `@pidf:client` 之后，中间有一个空格；没有把该条件放在 `pidf:affiliation` 后。这里记录请求目的和所列路径，不据此推断对端实际返回的地址。（§9.3.2.2；逐组动态数据段 7)B)e)）

## 适用边界

下列五种写法保留原文。对照 §9.3.1.2：PIDF 扩展模式以 `urn:3gpp:ns:mcpttPresInfo:1.0` 为目标命名空间，局部属性默认不限定命名空间；过滤器却把 `pidf:` 写在扩展元素和属性名上。不要把绑定声明误当作可以互换两个前缀的依据。这是原文对照，不是经运行验证的 XPath 或勘误。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [客户端何时在 SUBSCRIBE 中带过滤条件、如何读取 NOTIFY？](subscribe-to-mcptt-group-dynamic-data.md)
- [组所属服务器怎样核对入站 SUBSCRIBE 的过滤条件和标识？](group-owner-receives-group-dynamic-data-subscription.md)
- [组所属服务器返回逐组动态数据时，通知正文还有什么要求？](group-owner-notifies-per-group-dynamic-data.md)
- [对照逐组动态数据的正文结构](read-mcptt-per-group-dynamic-data-pidf.md)
- [对照按客户端和按用户定位 tuple 的过滤器](filter-mcptt-presence-notifications-by-client-or-user.md)
