# 同是 PIDF，怎样区分「查一个用户的别名」和「查一个别名的用户」？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9A.3.1.1–.2。先辨认正文是以用户为主，还是以功能别名为主：前者列出该用户关注的别名，后者列出该别名相关的用户。

## 先认主体：同一个 MIME 类型有两种视图

读到功能别名的 `application/pidf+xml` 正文，要解释根元素和下属条目。

§9A.3.1.1 把这项 PIDF 扩展分为按用户的功能别名信息、按功能别名的状态信息。两种正文都用 `<presence>` 作根；每个根含一个 `<tuple>`，每个 tuple 含一个 `<status>`。按用户语法首句引用 RFC 3863 [52]；按别名语法首句引用 RFC 3856 [51]，其根和 tuple 仍引用 RFC 3863 [52]。（§9A.3.1.1、§9A.3.1.2；引言两项用途；按用户语法首句及 1)、3)、6)；按别名语法首句及 1)、3)、6)）

## 按用户：根写用户，tuple 写客户端，条目写别名

正文表示一个 MCPTT 用户关注哪些功能别名。

根的 `entity` 是该用户的 MCPTT ID；tuple 的 `id` 是 MCPTT client ID。每个关注的别名在 `<status>` 下各有一个 `<functionalAlias>`，其 `functionalAliasID` 必须写该别名 ID。`status` 属性可说明该别名对该用户的激活状态，`expires` 属性可说明激活何时到期。关注一个别名不等于已经激活它。（§9A.3.1.2；按用户语法 2)、5)、7)–10)）

## 按别名：根和 tuple 都写别名，条目的 user 却写客户端

正文表示某个功能别名的状态，并按用户列出信息。

根的 `entity` 和 tuple 的 `id` 都设为功能别名 ID。对每个要提供信息的 MCPTT ID，在 `<status>` 下各有一个 `<functionalAlias>`；其 `user` 属性必须填写 MCPTT client ID。第 7) 项用 MCPTT ID 界定条目数，第 8) 项用 MCPTT client ID 指定属性值，不宜混写。`expires` 属性在这条通用语法中可选。（§9A.3.1.2；按别名语法 2)、5)、7)–9)）

## 发布关联在根下；接管意向在按用户视图的 status 下

需要表达报文与 SIP PUBLISH 的关系，或表达用户接管别名的意向。

两种视图均可在 `<presence>` 下带 `<p-id-fa>`，值是 SIP PUBLISH 请求的标识。按用户的语法另允许在 `<status>` 下放一个值为 `true` 的 `<take-over>`，表示用户想接管功能别名。它不是 `<functionalAlias>` 的属性，也不证明接管已获准。（§9A.3.1.2；按用户语法 4)、11)；按别名语法 4)）

## XSD 描述可编码的类型，正文决定当前视图必须填哪些属性

按表 9A.3.1.2-1 核对扩展字段的类型和取值。

`p-id-fa` 是 `xs:string`，`take-over` 是 `xs:boolean`。`functionalAlias` 的四个具名属性在 XSD 中均标作 optional：`functionalAliasID` 和 `user` 为 `xs:anyURI`，`expires` 为 `xs:dateTime`，`status` 为字符串枚举，只列 `activating`、`activated`、`deactivating`、`take-over-possible`。不要据 XSD 的 optional 漏掉按用户语法第 8) 项要求的别名 ID，或按别名语法第 8) 项要求的 user。XSD 另有元素通配位（0 至多个）和属性通配位，两者都是 `##any`、`lax`。（§9A.3.1.2；表 9A.3.1.2-1：三个元素声明、functionalAliasType 和 statusType；两种视图各第 8) 项）

## 基础 PIDF 元素不带前缀，扩展元素使用 mcpttPIFA10

需要判别 `application/pidf+xml` 正文里的基础元素和 MCPTT 功能别名扩展。

表 9A.3.1.2-2 把 `mcpttPIFA10` 对应到 `urn:3gpp:ns:mcpttPresInfoFA:1.0`；基础 PIDF 的 `urn:ietf:params:xml:ns:pidf` 是默认命名空间，不用前缀。表 9A.3.1.2-1 的 XSD 以该扩展 URI 为目标命名空间，元素默认 qualified，属性默认 unqualified。比如扩展元素是 `mcpttPIFA10:functionalAlias`，其具名属性是 `user`，不是 `mcpttPIFA10:user`。（§9A.3.1.2；表 9A.3.1.2-1：schema 声明；表 9A.3.1.2-2：前缀行与 NOTE）

## 适用边界

本页解释编码，不是一次激活成功的证据。另有一处原文差异：按别名编码的语法把 tuple 的 id 写作功能别名 ID，而别名所属服务器接收 PUBLISH 的 §9A.2.2.3.3 步骤 9) 却检查它与 handled MCPTT ID 是否相符。本版两处措辞不同，不能替实现选定一种解释。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看客户端怎样用按用户的 PIDF 发出状态变更请求。](publish-mcptt-functional-alias-status-change.md)
- [对照别名所属端接收 PUBLISH 的第 9) 步：tuple id 在流程里怎样核对。](check-functional-alias-publish-at-owning-mcptt-server.md)
- [对照具体 NOTIFY：何时必须带 expires，何时沿用 p-id-fa。](notify-mcptt-subscriber-of-functional-alias-status-at-owner.md)
- [查别名所属端在哪条通知里使用这种正文](notify-functional-alias-resolution-subscriber-of-activated-users.md)
- [区分 PIDF 正文与订阅里的过滤器](encode-functional-alias-presence-filters-by-user-or-alias.md)
