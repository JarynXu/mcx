# 组所属服务器收到归属变更 PUBLISH：回了 200，组里的用户条目就一定改了吗？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.3.3，组所属 MCPTT 服务器接收逐组归属信息。下述步骤按原文顺序执行；写明停止的分支不进入后续步骤。

## 先看这份 PUBLISH 是不是发给本组的控制功能

收到 SIP PUBLISH，Request-URI 含与该组关联的控制 MCPTT 功能的公共服务身份（PSI）。

还须同时满足四项：MCPTT 信息体（application/vnd.3gpp.mcptt-info+xml）含 `<mcptt-request-uri>` 和 `<mcptt-calling-user-id>`；P-Asserted-Service 携带 MCPTT ICSI（urn:urn-7:3gpp-service.ims.icsi.mcptt）；Event 为 presence；application/pidf+xml 正文按 §9.3.1.2 表示逐组归属信息。以上是本条入口，未为缺项请求指定统一错误码。（§9.2.2.3.3；入口条件 1)–5)）

## 组、用户和发布期限是三个独立的检查对象

满足本条五项入口条件。

从 MCPTT 信息体的 `<mcptt-request-uri>` 取被服务组 ID，从 `<mcptt-calling-user-id>` 取本次处理的用户 MCPTT ID（handled MCPTT ID）。Expires 缺失，或给了非零且小于 4294967295 的值，必须回 423 Interval Too Brief，Min-Expires 设为 4294967295，并停止。零值不触发这项 423。（§9.2.2.3.3；步骤 1)–3)）

## 先查组存在、用户是成员，再回 200

本条已取得组 ID 和用户 ID，且未因 Expires 返回 423。

按 TS 24.481 在组管理服务器中找不到该组，必须回 403 并停止；该用户不是该组成员，同样回 403 并停止。通过后，须回 200 OK，在响应的 Expires 中按 RFC 3903 填选定有效期。此时还没核 PIDF 内的组和用户，也没执行后面的条目修改。（§9.2.2.3.3；步骤 4)–6)a)）

## 200 后才核对 PIDF 的两个标识，再定位组条目

请求已通过组及成员检查，服务器已按步骤 6 响应。

PIDF 根 `<presence>` 的 entity 属性若不等于被服务组 ID，就停止剩余步骤；其 `<tuple>` 的 id 属性中的用户 MCPTT ID 若不同于 handled MCPTT ID，也停止。两项均匹配后，在 §9.2.2.3.2 的组条目列表中，以被服务组 ID 选出本次处理的组条目。步骤 7、8 写的是停止，未指定再回一个错误码。（§9.2.2.3.3；步骤 7)–9)b)）

## 零有效期：配置禁止解除归属时，要区分一般别名和最后一名绑定用户

前置检查通过，已定位组条目，选定有效期为零。检查组管理服务器中该组的组身份配置。

两种情况任一成立，步骤 10)a0) 要求拒绝 PUBLISH、回 403 并停止：① 用户已激活的功能别名命中 `<forbidden-deaffiliation-FAs>` 的一条 `<entry>`；② 已激活别名命中 `<forbidden-deaffiliation-if-last-FAs>` 的一条 `<entry>`，且该用户是最后一名将该别名绑定到该组的用户。注指向 §9A.2.2.2.7 了解已激活别名。这里的 403 写在步骤 6 的 200 之后，本条未解释如何调和两处最终响应。（§9.2.2.3.3；步骤 6)、10)a0)i)–ii) 及其 NOTE）

## 零有效期、未被别名规则拦截：删除组内用户条目

已到步骤 10)a)，选定有效期为零，且未在步骤 10)a0) 拒绝。

须从本组的用户条目列表中删除 MCPTT ID 等于原文所称 served MCPTT ID 的条目。步骤 2 定义的是 handled MCPTT ID，步骤 11 非零分支也用 handled；步骤 10)a)ii) 却写 served，本条未说明二者相等。这里既不是删除整个组，也不擅自把删除键改为 handled。（§9.2.2.3.3；步骤 2)、10)a)i)–ii)、11)a)ii)）

## 非零有效期：按 handled 用户 ID 查找或新建，再设置客户端列表和有效期

前置检查通过，已定位组条目，选定有效期非零。

在本组用户条目中找 MCPTT ID 等于 handled MCPTT ID 的条目；没有就插入使用该 ID 的新条目，并以新条目为本次处理对象。取 PIDF 的 `<presence>/<tuple>/<status>` 下每个 `<affiliation>` 子元素的 `client` 属性，用这些值设置该用户的客户端 ID 列表，并按选定有效期设置条目到期时间。此处没有让服务器沿用“客户端未列出就保留”的合并规则。（§9.2.2.3.3；步骤 11)a)i)–ii)、11)b)i)–ii)、11)c)i)–ii)）

## 条目处理后：取 p-id，进入组归属通知流程，再分别看紧急告警和重组

请求已走过适用的零或非零有效期条目分支，未在前面停止。

从 PIDF 根 `<presence>` 的子元素 `<p-id>` 识别 handled p-id，然后须针对被服务组 ID 执行 §9.2.2.3.5。若用户所归属的组有尚未解除的 MCPTT 紧急告警，须执行 §12.1.3.4；若客户端所归属的组已重组，须按 §16.2.4.3 通知该客户端组已重组。这是两个独立条件，不是二选一；步骤 12 本身只要求识别 p-id。（§9.2.2.3.3；步骤 12)–15)）

## 适用边界

本条在步骤 6 写回 200，又在步骤 10)a0) 的特定分支写拒绝并回 403；删除键的用字也与非零分支不同。保留两处原文差异，不把它们改写成一套发包或修正标识的实现建议。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看发送方如何向组所属服务器发布逐组归属变更](serving-server-publishes-affiliation-to-group-owner.md)
- [区分本页与为用户服务的服务器接收客户端逐用户 PUBLISH 的流程](serving-mcptt-server-processes-client-affiliation-publish.md)
- [查组所属服务器按组和用户维护哪些状态](group-owning-mcptt-server-affiliation-roles-and-stored-state.md)
- [查组所属服务器怎样发送归属变更通知](group-owner-notifies-per-group-affiliation-for-subscribing-user.md)
- [对照隐式归属的资格检查与状态变更](check-and-apply-implicit-affiliation-at-group-owner.md)
