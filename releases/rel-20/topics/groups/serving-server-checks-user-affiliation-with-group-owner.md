# 用户服务端如何向组所属服务器确认归属？为什么 NOTIFY 少了一台客户端，不一定表示退组？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.7。为用户服务的 MCPTT 服务器向组所属服务器查询一个被服务用户对一个组的归属。返回的是逐组归属信息；接收方按用户、客户端与组核对本地记录。

## 先确定组的控制功能，不能把目标用户 ID 当成 SIP 下一跳

用户服务端要查明，一名被服务用户是否已在组所属服务器成功归属到当前处理的组。

它须按 TS 24.229、RFC 3856 和 RFC 6665 生成初始 SIP SUBSCRIBE。Request-URI 填与该组 ID 关联的控制 MCPTT 功能的公共业务标识（PSI）。控制功能可在主系统或伙伴系统；若在不同信任域的伙伴系统，PSI 可指向伙伴入口网关，主系统也可经自身出口网关路由。文档不规定参与功能怎样确定相关 PSI，也不规定主系统怎样选择出口路由。本版本不支持用一条 SUBSCRIBE 同时订阅同一服务器所服务的多名用户的归属状态变化。（§9.2.2.2.7；初始 SUBSCRIBE 目的、步骤 1)、注 1–6）

## 组 ID 选对象，用户 ID 限定所查的人员

服务器正在构造初始 SUBSCRIBE。

须带 `application/vnd.3gpp.mcptt-info+xml`：`<mcptt-request-uri>` 填当前处理的组 ID，`<mcptt-calling-user-id>` 填被服务用户的 MCPTT ID。P-Asserted-Service 须含 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`。Accept 须含 `application/pidf+xml`，另须带 `application/simple-filter+xml`，按 §9.3.2 用被服务用户的 MCPTT ID 限定 presence 事件通知的逐用户范围。该过滤条件不把返回格式改为逐用户归属正文。（§9.2.2.2.7；初始请求 2)a)–b)、3)、6)–7)；2) 起句与注 6 同段）

## 初始请求：只取当前状态与继续收通知的区别

在初始 SIP SUBSCRIBE 中选择查询方式。

若只取当前状态，Expires 须设为 0；若还要后续通知，须设为 4294967295（2³²−1，注 7 所述的最大值）。这里的 0 是单次查询，不是取消已有订阅。（§9.2.2.2.7；初始请求 4)–5)、注 7）

## 续订或退订：改用对话内的 SUBSCRIBE

服务器要续订或退订已有订阅。

须生成对话内的 SIP SUBSCRIBE，Accept 仍须含 `application/pidf+xml`。要当前状态和后续通知就将 Expires 设为 4294967295；退订则设为 0。这是请求里的值，不是组归属条目回报的到期时间。（§9.2.2.2.7；对话内 SUBSCRIBE 1)–3)、注 8）

## 返回中列出用户、客户端及归属到期信息：确认对应待归属条目

收到 SIP NOTIFY，其 PIDF 正文按 §9.3.1 给出逐组归属。对其中每个符合条件的用户与客户端：`<presence>/<tuple>` 的 id 标识被服务用户，`<tuple>/<status>/<affiliation>` 的 client 标识被服务客户端，expires 给出归属到期信息。

在 §9.2.2.2.2 的用户条目下找该客户端，再找当前组。若组条目状态为 affiliating 且尚未过期，须改为 affiliated，并设置下次发布时间。条文用当前时刻以及从当前到本次归属到期的剩余时长的一半来表述该时间；更新的是下次发布时间，不是把归属有效期减半。（§9.2.2.2.7；收到 NOTIFY 后 1)a)–d)（client、expires 两项均标 d）及随后 1)a)i)–iv) 与两项更新）

## 未列出这个用户和客户端：对已归属或正在退出的条目如何处理

收到 §9.3.1 的逐组归属 PIDF 通知。在本地被服务用户及客户端下，当前组条目尚未到期，旧状态是 affiliated 或 deaffiliating；正文却找不到 tuple 的 id 与该用户相符、其 status 下 affiliation 的 client 与该客户端相符的组合。

服务器须把这个组条目标为 deaffiliated，并将到期时间设为当前时刻。此分支不要求通知带 p-id；不把其他用户或同一用户的其他设备一并改成退组。（§9.2.2.2.7；收到 NOTIFY 后 2)：本地条目 a)–d)、正文缺项 a)–d)、更新 a)–b)）

## 未列出的条目还在等待归属：必须再匹配 p-id 才走本分支

收到 §9.3.1 的逐组归属 PIDF 通知，`<presence>` 含 `<p-id>`。本地被服务用户及客户端下，当前组条目未到期且状态为 affiliating，其 affiliating p-id 等于通知的 p-id；正文没有该用户的 tuple id 与该客户端的 affiliation client 的对应组合。

须把该组条目标为 deaffiliated，并把到期时间设为当前时刻。只看到列表里没有这台客户端，不足以按本分支结束一个仍在等待的归属请求。（§9.2.2.2.7；收到 NOTIFY 后 3)：p-id 条件、本地条目 a)–d)、正文缺项 a)–d)、更新 a)–b)）

## 适用边界

这不是客户端订阅逐用户组归属的流程。未列出某台客户端时，不能跳过本地旧状态、到期时间和适用的 p-id 条件，直接推断用户所有设备都已退组；本条也不规定如何发现网关。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查本地归属记录如何按用户、客户端和组分层](serving-mcptt-server-affiliation-roles-and-stored-state.md)
- [对比另一跳：用户服务端怎样向订阅者发送逐用户归属通知](serving-server-notifies-per-user-mcptt-group-affiliation.md)
- [查用户服务端向组所属服务器发送的归属变更 PUBLISH](serving-server-publishes-affiliation-to-group-owner.md)
- [对照另一条路径：针对非本端服务用户的 SUBSCRIBE 转发](forward-affiliation-subscription-to-another-mcptt-user.md)
