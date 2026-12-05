# 用户服务端向组所属端发 PUBLISH：带哪些客户端，失败后删哪些记录？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.6。发送方是为 MCPTT 用户提供服务的服务器，处理对象是该用户与本次目标组。发出请求不是组所属端已确认归属。

## 请求归属、退组、已发布信息即将到期时的再次请求，都走 PUBLISH

为被服务用户请求归属到目标组、请求从该组解除归属，或因先前发布的信息即将到期而再次请求归属。

用户服务端须按 TS 24.229、RFC 3903 和 RFC 3856 生成 SIP PUBLISH。注 1 限定：本版本不支持用一条 PUBLISH 合带同一服务器服务的多名用户的归属变更；这不是说一名用户只能带一台客户端。（§9.2.2.2.6；注 1；开头三种发送目的与请求生成）

## Request-URI 指向目标组的控制功能；跨信任域可用出入口网关

用户服务端要为目标组选择 SIP PUBLISH 的 Request-URI。

须使用与目标 MCPTT 组 ID 关联的控制 MCPTT 功能的公共业务标识（PSI）；控制功能可在主系统或伙伴系统。若它在不同信任域的伙伴系统，该 PSI 可以标识伙伴系统的入口网关；主系统也可以经自己的出口网关转发。不是要求两侧都部署或都经过网关。参与功能如何确定控制功能或伙伴网关的 PSI、主系统如何经出口网关选路，不属本规范所定。（§9.2.2.2.6；步骤 1)；注 2–6）

## 正文写组和用户，P-Asserted-Identity 写发送服务器

用户服务端构造这条 PUBLISH。

在必带的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<mcptt-request-uri>` 填本次目标组 ID，`<mcptt-calling-user-id>` 填被服务用户的 MCPTT ID。`P-Asserted-Service` 头须含 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；`P-Asserted-Identity` 头须填本 MCPTT 服务器的公共业务标识。不要把发起用户的 ID 当成服务器的 PSI。（§9.2.2.2.6；步骤 2)a)–b)、3)、6)）

## 归属请求的 Expires 为最大值，解除归属请求为零

该 SIP PUBLISH 是归属请求或解除归属请求。

请求归属时 Expires 必须设为 4294967295，即 2³²−1，注 7 指出这是该头字段定义的最大值；请求解除归属时必须设为 0。这个值是 SIP 请求头，不是给 PIDF 中的每个组设置到期属性。（§9.2.2.2.6；步骤 4)、5)；注 7）

## 为这次发布生成 p-id，只回填给符合四个条件的组条目

先从 §9.2.2.2.2 的用户列表中找到 MCPTT ID 等于被服务 ID 的条目，再看其下各客户端的组条目。

服务器须为本次发布设定全局唯一的 current p-id。对这个用户各客户端下的组记录，只要组 ID 是目标组、状态为 `affiliating`、尚未到期、且 affiliating p-id 未设置，就须把本次 p-id 写入该记录。不是覆盖该组已有的全部 p-id。（§9.2.2.2.6；步骤 7)、8)a)–b)、9)a)–c)）

## 逐组 PIDF 列出全部符合条件的客户端，并携带本次 p-id

发送方按 §9.3.1.2 构造必带的 `application/pidf+xml` 逐组归属信息。

取被服务用户的每个客户端条目：如果其组列表中有目标组，且该组条目未到期、状态是 `affiliating` 或 `affiliated`，正文须列出该客户端的 ID。这个筛选不要求该组记录的 p-id 先前为空。服务器须把本次 p-id 写入根元素 `<presence>` 的子元素 `<p-id>`，不得在 `<affiliation>` 上带 `expires` 属性，随后按 TS 24.229 发出 PUBLISH。（§9.2.2.2.6；步骤 10)a)–d)；紧随其后的 p-id、expires 与发送要求）

## timer F 到期或收到 3xx 至 6xx：清理该用户各客户端下的目标组记录

为被服务用户与该组发送的归属或解除归属 PUBLISH 的 timer F 到期，或服务器收到针对该 PUBLISH 的 3xx、4xx、5xx 或 6xx 响应。

服务器须删除被服务用户各客户端条目中、组 ID 等于本次目标组 ID 的每个组条目。清理条件不再按 `affiliating`、`affiliated`、是否过期或 p-id 过滤；也不是删除其他用户的同组记录，或删除该用户的整份客户端列表。（§9.2.2.2.6；发送后的超时或响应分支；清理步骤 1)a)–c)）

## 适用边界

本页说明组归属 PUBLISH 从用户服务端发往组所属端，不是客户端向用户服务端发布兴趣，也不是向另一用户转发 PUBLISH。本条未规定如何发现对端服务地址，也未在此给出 2xx 后的归属判定。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查上一步：哪些客户端组状态变化会让服务端向组所属端发起变更](serving-mcptt-server-processes-client-affiliation-publish.md)
- [查被服务用户、客户端和组条目的存储层次](serving-mcptt-server-affiliation-roles-and-stored-state.md)
- [查用户服务端怎样向组所属服务器订阅并判定归属结果](serving-server-checks-user-affiliation-with-group-owner.md)
- [对照另一条路径：目标用户不由本端服务，怎样转发 PUBLISH](forward-affiliation-publish-for-a-user-served-elsewhere.md)
