# 查一个 MCPTT 用户已归属哪些组：SUBSCRIBE 发给谁，NOTIFY 怎么读？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.1.3 规定客户端查询组归属状态的 SIP 过程。查询从用户出发找组，不是从组出发找成员，也不改变归属状态。

## Request-URI 指向服务功能，消息体才写要查的人

要查本人在一个 MCPTT 客户端上已归属的组，或另一个 MCPTT 用户已归属的组。

客户端须生成初始 SIP SUBSCRIBE。Request-URI 填为 MCPTT 用户服务的始发参与 MCPTT 功能的公共业务标识（PSI）。在 application/vnd.3gpp.mcptt-info+xml 消息体的 `<mcptt-request-uri>` 中填目标用户的 MCPTT ID。P-Preferred-Service 须带 MCPTT 的 ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`。注 1 也说明，UE 用本过程查明用户实际成功归属了哪些组。（§9.2.1.3；注 1、发现范围 1)–2) 和初始 SUBSCRIBE 生成段；初始请求 1)–3)）

## 查本人在这台客户端的状态，要写客户端 ID

组装初始 SUBSCRIBE，并确定要接收的表示格式及是否按客户端筛选。

Accept 须包含 application/pidf+xml。若查本用户在本客户端上已归属的组，还须带 application/simple-filter+xml 消息体，按 §9.3.2 用本客户端的 MCPTT client ID 限定 presence 事件通知的内容。它筛选的是“哪台客户端上的状态”；前一消息体中的 MCPTT ID 指的是“查谁”。（§9.2.1.3；初始请求 2)、6)–7)；第 7) 项内引 §9.3.2）

## 首次查询：只取当前状态用 0，还要后续通知用 4294967295

初始 SUBSCRIBE 的 Expires 取值由客户端想要的结果决定。

只取当前状态时，Expires 须设为 0；要当前状态和后续通知时，须设为 4294967295。注 2 把后者说明为 Expires 的最大值（2³²−1）。这是请求中填写的数，不是承诺订阅永久有效。（§9.2.1.3；初始请求 4)–5)、注 2）

## 已有订阅：在原对话内续订或退订

客户端重新订阅或取消订阅。

客户端须在原对话内发送 SIP SUBSCRIBE，Accept 仍须包含 application/pidf+xml。要当前状态和后续通知时，Expires 须设为 4294967295；要退订时须设为 0。因此，同一个 0 在初始查询中表示只取当前状态，在这个对话内退订分支中表示结束订阅。（§9.2.1.3；初始请求 5)；对话内 SUBSCRIBE 生成段、1)–3) 和注 3）

## 收到 NOTIFY 后按组和客户端判定；p-id 若出现，指向触发通知的 PUBLISH

收到的 SIP NOTIFY 含有 application/pidf+xml 消息体，其中是按 §9.3.1 构造的逐用户归属信息。

客户端须依据该消息体，判定所列客户端上该用户对每个 MCPTT 组的归属状态。若消息体根元素 `<presence>` 包含子元素 `<p-id>`，其值标识触发发送这条 NOTIFY 的 SIP PUBLISH 请求，不是当前 SUBSCRIBE 请求的标识。（§9.2.1.3；末段：接收 NOTIFY、§9.3.1 的逐用户信息和可选 p-id）

## 适用边界

这里只读查询端如何订阅和解析通知。不以发出请求证明获得查询权限、订阅已获准、状态已变更或某个组的归属已成功。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [另查 MCPTT 用户档中“查询已归属组”的许可](../identity/mcptt-user-profile-affiliation-request-permissions.md)
- [反过来查一个组当前的已归属成员：名单有哪些标识？](affiliated-member-roster-and-functional-aliases.md)
- [查组归属模式与客户端前提](distinguish-explicit-and-implicit-mcptt-group-affiliation.md)
- [查客户端怎样订阅组动态数据](subscribe-to-mcptt-group-dynamic-data.md)
