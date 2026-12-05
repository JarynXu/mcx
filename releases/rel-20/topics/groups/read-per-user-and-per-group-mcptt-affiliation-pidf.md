# 逐用户和逐组归属的 PIDF 都有 tuple，它们的 id 分别是谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.3.1.2 前两段语法。读归属正文时先看视角：逐用户是「用户 → 客户端 → 组」，逐组是「组 → 一名用户 → 客户端」。它们使用相同的 MIME 类型 `application/pidf+xml`，但同名的 `id` 不代表同一类对象。

## 逐用户：根标识用户，每个客户端占一个 tuple

正文表示逐用户归属信息（per-user affiliation information）。

根元素是 `<presence>`，其 `entity` 是用户的 MCPTT ID。根下每个 MCPTT 客户端各有一个 `<tuple>`；该 tuple 的 `id` 是客户端 ID，并有一个 `<status>` 子元素。例如，同一用户有 A、B 两个客户端，就以 A、B 各自的 ID 区分两个 tuple。（§9.3.1.2；逐用户归属构造 1)–3)、5)–6)）

## 逐用户：客户端关注的每个组，各有一个 affiliation

已经在逐用户正文里选中了一个客户端的 tuple。

该 tuple 的 `<status>` 下，用户在此客户端关注的每个组各占一个 `<affiliation>`，其 `group` 属性是该组的 MCPTT 组 ID。每个 `<affiliation>` 可带 `status` 属性表示用户在此客户端对该组的归属状态，可带 `expires` 属性表示该归属的到期时间。外层的 `<status>` 元素与内层可选的 `status` 属性不是一回事。（§9.3.1.2；逐用户归属构造 6)–10)）

## 逐组归属：根标识组，唯一的 tuple 标识一名用户

正文表示逐组归属信息（per-group affiliation information），而不是逐组动态数据。

根 `<presence>` 的 `entity` 是 MCPTT 组 ID。根下只有一个 `<tuple>`，其 `id` 是用户的 MCPTT ID，tuple 下有一个 `<status>`。这里不是“全组每人一个 tuple”，也不是“每个客户端一个 tuple”。（§9.3.1.2；逐组归属构造 1)–3)、5)–6)）

## 逐组归属：客户端用 affiliation 的 client 属性表示

已选定这个组以及唯一 tuple 指明的用户。

在该用户的 `<status>` 下，其关注此组的每个客户端各有一个 `<affiliation>`。每项含一个 `client` 属性，值是客户端的 MCPTT client ID；可另含 `expires` 表示该用户在这个客户端对该组的归属到期时间。若 A、B 两个客户端都关注该组，这里是一名用户的同一个 tuple 下有两项 affiliation，不是两个 tuple。（§9.3.1.2；逐组归属构造 6)–9)）

## 逐组归属：已激活的功能别名挂在用户状态下，不挂在客户端条目下

逐组归属正文要表达由 tuple 的 id 标识的组成员已激活的功能别名。

每个这样的别名可在 `<status>` 下有一个 `<functionalAlias>` 子元素，`functionalAliasID` 属性取相应别名的 ID。它与 `<affiliation>` 同为 `<status>` 的子元素，不是每个客户端的 `<affiliation>` 再各复制一份别名。（§9.3.1.2；逐组归属构造 6)、7)、10)）

## 两种正文都可在根下带 p-id；两段引述的 RFC 并不完全相同

需要将归属正文关联到一个 SIP PUBLISH 请求，或核对构造依据。

两段第 4 项都允许根 `<presence>` 带 `<p-id>` 子元素，值是一个 SIP PUBLISH 请求的标识，不是用户、客户端或组 ID。逐用户段首引 RFC 3863；逐组归属段首引 RFC 3856，但其根和 tuple 的构造项仍明引 RFC 3863。上述构造项均据本版文字，不把 RFC 号改写成一致。（§9.3.1.2；逐用户与逐组归属各自的引导句及 1)、3)、4)）

## 适用边界

这里讲两种归属正文的构造，不是第三种逐组动态数据正文，也不是通知流程。语法说某字段“可含”，不排除具体流程要求必带；不能从元素缺失推断归属状态或默认到期时间。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [同一 MIME 类型还有第三种用途：如何区分组动态数据与归属信息？](distinguish-mcptt-affiliation-and-group-dynamic-pidf.md)
- [查逐用户通知流程：服务端怎样选择客户端并过滤组条目？](serving-server-notifies-per-user-mcptt-group-affiliation.md)
- [查逐组归属通知流程：何时要求 affiliation 带 expires，何时带 p-id？](group-owner-notifies-per-group-affiliation-for-subscribing-user.md)
- [对照逐组动态数据正文的标识与条目](read-mcptt-per-group-dynamic-data-pidf.md)
- [查归属相关属性的 XSD 类型和命名空间](mcptt-pidf-extension-attributes-namespaces-and-state-values.md)
