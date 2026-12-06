# 功能别名订阅过滤器：同一条路径，什么时候填用户 ID，什么时候填别名 ID？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9A.3.2.1–.2。两种过滤器都选 PIDF 的 `<tuple>`，按用户查用 MCPTT ID，按功能别名查用功能别名 ID。

## 先分清过滤条件和通知内容

要限制 presence 事件包通知中的功能别名信息。

这里扩展的是 RFC 4661 [63] 的 `application/simple-filter+xml` 正文。按用户限制，选择某个用户的功能别名信息；按功能别名限制，选择某个别名的信息。该正文描述要选什么，不是携带当前激活结果的 PIDF 正文。（§9A.3.2.1；Introduction 两段：RFC 4661 过滤正文及两种限制）

## 两种正文都要声明两组命名空间

无论按用户还是按别名筛选。

根元素是 `<filter-set>`。其子元素 `<ns-bindings>` 中须有两项 `<ns-binding>`：一项的 `prefix` 为 `pidf`，`urn` 为 `urn:ietf:params:xml:ns:pidf`；另一项的 `prefix` 为 `mcpttPIFA10`，`urn` 为 `urn:3gpp:ns:mcpttPresInfoFA:1.0`。后面的选择路径只写 `pidf:` 前缀，不代表第二项声明可以省略。属性名按本版原文是 `urn`。（§9A.3.2.2；按用户、按功能别名两段各自的引导句及 1)–4)）

## 过滤器自己的 id，不是用来匹配用户或别名的那个 id

在 `<filter-set>` 下构造 `<filter>`。

`<filter>` 自身须有按 RFC 4661 [63] 构造的 `id`，不带 `uri` 或 `domain` 属性。它的子元素 `<what>` 中有 `<include>`，而 `<include>` 不带 `type` 属性。用于匹配目标的是 `<include>` 的文本，不是 `<filter>` 的 `id` 属性。（§9A.3.2.2；两段各自的 5)A)–C)、6)、7)A)–B)）

## 相同的 tuple/@id 路径，中间填的标识分两种

为 `<include>` 填写选择表达式。

两种写法都是三段拼接：开头是 `//pidf:presence/pidf:tuple[@id="`，中间放标识值，结尾是 `"]`。按用户筛选，中间放 MCPTT ID；按功能别名筛选，中间放功能别名 ID。二者匹配的都是 `pidf:tuple` 的 `id` 属性，不是把按别名筛选改成匹配 `<functionalAlias>`。（§9A.3.2.2；按用户限制 7)B)：the MCPTT ID；按功能别名限制 7)B)：the functional alias ID）

## 适用边界

这里只编码订阅过滤条件。§9A.3.1.2 的按用户 PIDF 把 tuple 的 id 写作 MCPTT client ID，本节的按用户过滤值写的是 MCPTT ID；本页不假定两者相等，也不自行补充映射或转义规则。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [按用户过滤的实例：别名所属端怎样核对过滤器里的用户和请求里的用户？](receive-functional-alias-user-status-subscription-at-owner.md)
- [按别名过滤的实例：为用户服务的服务器怎样发起激活者查询？](resolve-functional-alias-activators-from-owning-mcptt-server.md)
- [查接收反查订阅的入口条件](receive-functional-alias-resolution-subscription-at-owner.md)
- [对照两种 PIDF 正文各把哪个 ID 写进 tuple](read-mcptt-functional-alias-pidf-by-user-or-by-alias.md)
