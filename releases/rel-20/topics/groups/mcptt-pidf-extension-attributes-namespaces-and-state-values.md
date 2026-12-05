# 读 MCPTT 的 PIDF：归属状态、组状态和组呼标志分别看哪个字段？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.3.1.2。表 9.3.1.2-1 定义 PIDF 扩展的 XML 元素、类型和属性；表 -2 指定命名空间；表 -3 给出组状态的 ABNF 取值。

## 先认命名空间，再找扩展元素

要在 application/pidf+xml 正文里区分 PIDF 自身的元素和 MCPTT 增加的元素。

表 -2 把 PIDF 的 urn:ietf:params:xml:ns:pidf 设为正文的默认命名空间，不用前缀；MCPTT 扩展使用前缀 mcpttPI10，对应 urn:3gpp:ns:mcpttPresInfo:1.0。表 -1 的目标命名空间就是后者，元素形式默认为 qualified，局部属性默认为 unqualified。因此，扩展元素所属的命名空间不能直接套到它的无前缀属性上。扩展中 p-id 是字符串，不是日期或 URI 类型。（§9.3.1.2；表 9.3.1.2-1：schema 声明、p-id 元素、表 9.3.1.2-2：前缀映射及表注）

## 某项归属：看 affiliation 的 status 属性

读 affiliationType 的四个具名属性。

group 和 client 都是 xs:anyURI；status 用 statusType；expires 是 xs:dateTime，不是秒数。这四个属性在 XSD 中均标为可选。statusType 是字符串枚举，仅列 affiliating、affiliated、deaffiliating 三个拼写，没有 deaffiliated。这里描述字段类型，不代表具体流程一定允许省略 expires。（§9.3.1.2；表 9.3.1.2-1：affiliation、affiliationType、statusType）

## 功能别名：ID 与到期时间不是子元素

读 functionalAlias 元素的功能别名标识或到期时间。

functionalAliasType 把 functionalAliasID 定义为可选的 xs:anyURI 属性，把 expires 定义为可选的 xs:dateTime 属性。该类型与 affiliationType 都允许零个到任意多个由通配符匹配的子元素，子元素和附加属性的通配符均采用 lax 处理。这是类型内部的扩展能力，不是“每个用户可以出现多少个别名”的业务规则。（§9.3.1.2；表 9.3.1.2-1：functionalAlias、functionalAliasType 及 affiliationType 的两个通配符）

## 组本身的状态：看 groupStatus 元素的文本，不查归属枚举

要判断组状态的取值和改变状态的人。

XSD 把 groupStatusType 定义为 xs:string 的简单内容扩展，可用 ModifiedBy 属性（xs:anyURI）表示修改者。字符串类型本身没有枚举；表 -3 的 ABNF 另列 in-peril 和 emergency 两个小写状态值。不要把 affiliation 的三个 status 枚举拿来解析 groupStatus，也不要把属性名的首字母 M 改为小写。（§9.3.1.2；表 9.3.1.2-1：groupStatus、groupStatusType、表 9.3.1.2-3：in-peril-value 与 emergency-value）

## 附加组数据：广播别名、重组别名和组呼标志

从 additionalDataType 找组别名或组呼是否正在进行。

表 -1 将 groupBroadcastAlias 与 groupRegroupAlias 定义为 xs:anyURI 属性，将 groupCallOngoing 定义为 xs:boolean 属性，三者均可选。表中没有为 groupCallOngoing 指定默认值；缺失与显式写 false 不能仅凭这张表视为同义。（§9.3.1.2；表 9.3.1.2-1：additionalData、emptyType 与 additionalDataType）

## 适用边界

这些表说明字段怎样编码，不单独决定一条消息何时发送、出现几个用户或客户端，或者缺字段时业务上取什么值。XSD 标为可选，不等于每条 SIP 流程都可省略。此处没有验证任何终端或服务器的实现。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查三种用途：同为 PIDF，怎样分清逐用户归属、逐组归属和逐组动态数据？](distinguish-mcptt-affiliation-and-group-dynamic-pidf.md)
- [对照组动态数据 NOTIFY：XSD 可选的 expires 在哪一步必须带？](group-owner-notifies-per-group-dynamic-data.md)
- [对照逐组归属 NOTIFY：什么时候要带 expires，什么时候还要带 p-id？](group-owner-notifies-per-group-affiliation-for-subscribing-user.md)
- [查逐用户和逐组流程怎样组织归属正文](read-per-user-and-per-group-mcptt-affiliation-pidf.md)
- [查组动态数据正文怎样摆放组状态与成员](read-mcptt-per-group-dynamic-data-pidf.md)
