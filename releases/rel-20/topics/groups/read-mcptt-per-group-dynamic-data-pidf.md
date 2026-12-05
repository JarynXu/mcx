# 逐组动态数据 PIDF：怎样从组找到成员、客户端和功能别名？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.3.1.2「逐组动态数据」这段语法。按三层读：`presence@entity` 指组，`tuple@id` 指已归属成员，`affiliation@client` 指该成员对这个组有兴趣的客户端。下文 `元素@属性` 表示该元素上的 XML 属性。

## 组层：entity 标识组；组状态和修改人可以不带

正在读取表示逐组动态数据的 `application/pidf+xml` 正文。

本段按 RFC 3856 引入正文构造，根元素 `<presence>` 则按 RFC 3863，`entity` 属性取本组 MCPTT group ID。根下可以有 `<groupStatus>`，其值按表 9.3.1.2-3 选；该元素可以带 `ModifiedBy` 属性。有组标识不代表正文必有组状态或修改人。（§9.3.1.2；逐组动态数据段引导句及第 1)–4) 项）

## 组的附加数据：区分属性和子元素；进行中标志有两种原文拼写

需要读取组广播别名、重组别名或组呼进行中信息。

`<additionalData>` 是 `<presence>` 的可选子元素。其上的组广播别名 `groupBroadcastAlias` 和重组别名 `groupRegroupAlias` 都是可选属性，不是子元素。组呼进行中也列作可选属性，但第 8) 项写作 `groupCallOnoing`，同条表 9.3.1.2-1 的 XSD 声明为 `groupCallOngoing`；本版两处不一致。（§9.3.1.2；逐组动态数据段第 5)–8) 项；拼写对照表 9.3.1.2-1 的 additionalDataType 属性声明）

## 一个已归属用户一个 tuple，不是一个客户端一个 tuple

需要从这份组数据中找成员及其客户端。

对本组的每个已归属 MCPTT ID，`<presence>` 下有一个 `<tuple>`；其 `id` 填组成员的 MCPTT ID。每个 `<tuple>` 有一个 `<status>`。如果该用户在某个 MCPTT 客户端上对本组有兴趣，该客户端就对应 `<status>` 下的一个 `<affiliation>`，其 `client` 属性填该客户端的 ID。成员按已归属来选；客户端按用户是否在该客户端上对组有兴趣来选。（§9.3.1.2；逐组动态数据段第 9)–13) 项）

## 通用语法可省 expires，指定的组动态数据 NOTIFY 不可省

判断 `<affiliation>` 上是否应有 `expires` 属性。

本段语法允许它带 `expires`，表示该用户在该客户端对该组的归属何时到期。但组所属服务器按 §9.2.2.3.10 生成动态数据变化通知时，该流程要求在 `<affiliation>` 中包含这个属性。前者规定正文能表达什么，后者限定这类通知必须表达什么；两者都不是 SIP 的 Expires 头。（§9.3.1.2；逐组动态数据段第 14) 项；对照 §9.2.2.3.10 步骤 2)a)）

## 功能别名归到用户的 status，不挂在某个客户端下面

要表示 `tuple@id` 标识的组成员已经激活的功能别名。

对该成员已激活的每个功能别名，`<status>` 下可以有一个 `<functionalAlias>` 子元素，`functionalAliasID` 属性取对应的功能别名 ID。这与组层 `<additionalData>` 上的广播、重组别名不是同一字段，也不要求每个成员都有功能别名。（§9.3.1.2；逐组动态数据段第 15) 项；组层属性对照第 6)–7) 项）

## 适用边界

这不是逐组归属信息，也不是订阅过滤器；本页描述正文结构，不规定订阅权限、变化触发条件或发送时机。规范正文与 XSD 对一个属性的拼写不同，不能据此断言两种拼写可互换。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [先判断 MIME 正文表达归属还是组动态数据](distinguish-mcptt-affiliation-and-group-dynamic-pidf.md)
- [查组所属服务器发动态数据 NOTIFY 时怎样选组、为什么必须带 expires](group-owner-notifies-per-group-dynamic-data.md)
- [从客户端看：怎样订阅组动态数据，Expires 为 0 各表示什么](subscribe-to-mcptt-group-dynamic-data.md)
- [对照逐用户和逐组归属正文的标识与条目](read-per-user-and-per-group-mcptt-affiliation-pidf.md)
- [核对组动态数据属性名和组状态值](mcptt-pidf-extension-attributes-namespaces-and-state-values.md)
- [对照逐组订阅过滤器的原文路径](select-mcptt-group-dynamic-data-with-presence-filter.md)
