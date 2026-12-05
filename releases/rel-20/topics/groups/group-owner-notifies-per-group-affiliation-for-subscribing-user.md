# 组所属服务器发归属 NOTIFY：报告整组成员，还是订阅者在该组的归属？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.3.5：组所属 MCPTT 服务器向订阅者通报所服务组的归属状态变化。一个组是查询范围；生成通知用的是该组内与订阅者 MCPTT ID 匹配的用户条目，不是全组成员名单。

## 先用组 ID 找到组条目

组所属服务器要把所服务组的归属状态变化通知给 handled MCPTT ID 标识的订阅者。

服务器须在 §9.2.2.3.2 的组信息列表中，选择组 ID 等于本次所服务组 ID（served MCPTT group ID）的条目。此步匹配的是组，不是订阅者。（§9.2.2.3.5；通知对象与目的、1)a)–b)）

## 再用订阅者的 MCPTT ID 找到组内用户条目

已按所服务组 ID 选定组信息条目。

服务器须在该组的用户条目列表内，选取用户 MCPTT ID 等于本次处理的 MCPTT ID（handled MCPTT ID）的条目，作为后续生成通知所用的用户条目。不能用组 ID 代替用户 ID，也不是遍历全组后把所有用户一并通报。（§9.2.2.3.5；引导段、2)a)–b) 及其结句）

## 逐组 PIDF：到期属性写在 affiliation 上

服务器已在指定组中选出与 handled MCPTT ID 匹配的用户条目。

服务器须依 §9.3.1 和该用户条目对应的列表生成逐组归属信息，正文类型为 `application/pidf+xml`。其中 `<affiliation>` 元素必须含 `expires` 属性。这里要求的是 XML 元素属性，不是把 SIP 的 `Expires` 头字段加到 NOTIFY。（§9.2.2.3.5；3) 引导段及 3)a)；内引 §9.3.1）

## 变更处理流程已识别 p-id 时，填回原值

本通知流程由 §9.2.2.3.3 调用，且该变更处理流程已识别本次处理的 p-id。

服务器须将该值填入 NOTIFY 的 PIDF 正文，位置是根元素 `<presence>` 的子元素 `<p-id>`。这不是要求每条 NOTIFY 都新建一个 p-id。（§9.2.2.3.5；3)b)；内引 §9.2.2.3.3）

## 把生成的正文放进对应订阅的 NOTIFY

服务器已为 §9.2.2.3.4 创建的订阅准备好逐组归属信息。

服务器按 TS 24.229 和 RFC 6665 为该项订阅发送 SIP NOTIFY，须在请求中带上刚生成的逐组 `application/pidf+xml` 正文。它不是向全组成员广播一条新请求。（§9.2.2.3.5；4)；内引 §9.2.2.3.4）

## 适用边界

为用户服务的服务器发送逐用户通知是另一条流程（§9.2.2.2.5）。不要把那里的过期条目排除、已解除归属条目排除和逐客户端过滤搬到本条。这里说的是逻辑角色，不要求两个角色部署在不同机器上。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看订阅方：为用户服务的服务器怎样向组所属端查询、怎样解读 NOTIFY？](serving-server-checks-user-affiliation-with-group-owner.md)
- [作对照：为用户服务的服务器怎样生成逐用户通知、排除组条目？](serving-server-notifies-per-user-mcptt-group-affiliation.md)
- [查组所属服务器怎样接收和处理变更 PUBLISH](group-owner-receives-mcptt-group-affiliation-change.md)
- [查组所属服务器怎样接收归属状态订阅](group-owner-receives-per-user-affiliation-subscription.md)
