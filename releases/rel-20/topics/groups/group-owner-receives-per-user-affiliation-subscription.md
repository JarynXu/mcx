# 组所属服务器接收归属订阅：为什么有时回 423，有时回 403？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.3.4。接收方是组所属的 MCPTT 服务器。这里处理的是按用户过滤的组归属状态订阅，不是用 PUBLISH 改变归属。

## 先匹配五项：地址、信息体、业务标识、事件、用户过滤器

组所属服务器收到 SIP SUBSCRIBE，要判断是否走本流程。

须同时满足：① Request-URI 含该组对应的控制 MCPTT 功能的公共业务标识（PSI）；② application/vnd.3gpp.mcptt-info+xml 正文含 `<mcptt-request-uri>` 和 `<mcptt-calling-user-id>`；③ P-Asserted-Service 头含 MCPTT 的 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；④ Event 头含 presence 事件类型；⑤ application/simple-filter+xml 正文按 §9.3.2 限定该用户的 presence 通知内容，过滤器中的 MCPTT ID 与信息体的 `<mcptt-calling-user-id>` 相同。（§9.2.2.3.4；开头注（单请求不支持多用户）；接收条件 1)–5)）

## Request-URI 指向控制功能，正文里的两个元素才给出组和用户

请求满足上述五项条件。

服务器须从 MCPTT 信息体的 `<mcptt-request-uri>` 读出所服务的组 ID（served MCPTT group ID），从 `<mcptt-calling-user-id>` 读出本次处理的用户 ID（handled MCPTT ID）。不要把 SIP 的 Request-URI 当作要查询的组 ID。（§9.2.2.3.4；服务器步骤 1)–2)；地址对照接收条件 1)）

## Expires 缺失，或非零且小于 4294967295：回 423，停止

请求已匹配，服务器检查 SUBSCRIBE 的 Expires 头。

Expires 缺失，或值非零且小于 4294967295 时，服务器须回 SIP 423（Interval Too Brief），在响应中设置 Min-Expires 为 4294967295，并停止后续步骤。Expires 为 0 不触发这一步的 423，并不免除后面的检查。（§9.2.2.3.4；服务器步骤 3)：缺失或非零且小于阈值；响应头与停止条件）

## 先查组是否存在，再查该用户是不是组成员

请求没有在 Expires 检查处停止。

若组管理服务器中不存在该组 ID 对应的 MCPTT 组，组所属服务器须回 SIP 403（Forbidden）并停止。若组存在，但本次处理的用户不是该组成员，也须回 403 并停止。第二项查的是成员身份，不是“当前是否已归属”；仅凭 403 无法区分这两种原因。（§9.2.2.3.4；服务器步骤 4)–5)；组存在性引用 TS 24.481；拒绝响应引用 TS 24.229、RFC 3903 和 RFC 3856）

## 200 回应 SUBSCRIBE；订阅期间的信息变化另行通知

请求没有因有效期、组不存在或用户不是组成员而停止。

服务器须按 TS 24.229 和 RFC 6665 为 SUBSCRIBE 生成 SIP 200（OK）。在订阅有效期间，服务器须按 §9.2.2.3.5 向订阅者通知信息变化。本条末段把变化的信息写作“served MCPTT ID”的信息；前面识别用户的步骤写的是“handled MCPTT ID”。200 本身不证明该用户已归属。（§9.2.2.3.4；服务器步骤 6)；末段：订阅期间的变化通知，内引 §9.2.2.3.5）

## 适用边界

本版不支持用一条 SIP SUBSCRIBE 订阅同一 MCPTT 服务器所服务的多名用户的归属状态变化。下列响应规则针对匹配入口条件的请求；本条未指定不匹配时的响应。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看请求的另一端：为用户服务的服务器怎样向组所属服务器确认归属](serving-server-checks-user-affiliation-with-group-owner.md)
- [对照：SUBSCRIBE 发给为用户服务的服务器时，对象和检查条件有何不同](serving-mcptt-server-receives-user-affiliation-subscription.md)
- [查组侧 NOTIFY 选取哪个用户、如何生成正文](group-owner-notifies-per-group-affiliation-for-subscribing-user.md)
