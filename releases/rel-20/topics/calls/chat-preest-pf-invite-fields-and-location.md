# 预建立聊天组呼：参与功能把不带关联组标识的 REFER 转成 INVITE 时，地址、优先级和位置怎样填？

始发侧参与 MCPTT 功能已经从组标识找到控制方，并已[向客户端发送 REFER 的 200](chat-preest-pf-controlling-psi-and-refer-200.md)。它须按 §6.3.2.1.4 生成另一条 SIP INVITE。同一个组标识用于查找目的地，也进入新请求的消息体，但请求行和消息体填的不是同一个值：

| INVITE 中的位置 | 应填的值 |
|---|---|
| 请求行的 `Request-URI` | 控制 MCPTT 功能的公共服务标识（PSI）。本分支第 1 项查这个标识；第 4 项写目的地址时，原文回指 `step 13)`。 |
| `application/vnd.3gpp.mcptt-info+xml` 中的 `<mcptt-request-uri>` | 从入站 REFER 的 `Refer-To` 所指 `cid` 正文（`application/resource-lists+xml`）复制组标识，取 `<resource-lists>/<list>/<entry>` 的 `uri` 属性。 |
| `Resource-Priority` 头字段 | 来件带此头时，出站 INVITE 须按 TS 24.229 加入该头，采用来件指示的值。 |

**位置取决于话权请求和主叫用户配置。** 第 7 项针对按 §6.4 判定为隐式请求向始发客户端授予话权的 REFER，不需要先收到授予话权的结果。按主叫的 MCPTT ID 找到用户配置档；以下两条都要求其 `<ruleset>` 中的 `<allow-location-info-when-talking>` 为 `true`：

- 来件带 `application/vnd.3gpp.mcptt-location-info+xml` 正文，且 `<location-info>` 根元素中有 `<Report>`：须把这份位置正文复制到 INVITE。
- 若不满足前一组条件，但参与功能已有**始发客户端**的位置，且上述配置仍为 `true`：须在 INVITE 中加入同类型的位置正文，根元素 `<location-info>` 中含 `<Report>`。

第 8 项要求按 TS 24.229 转发 INVITE，不以第 7 项是否纳入位置为条件。本段也没有要求为了填报位置发起一次定位查询。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.2.1，无关联组标识分支步骤 1、3–8。上述配置档由本文所引 TS 24.484 定义。
