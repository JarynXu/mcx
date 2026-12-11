# 发起或加入按需聊天组呼时，初始 INVITE 的业务标签和会话定时器该怎么写？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.1。MCPTT 用户请求发起或加入按需聊天组呼，客户端已通过组文档检查，正在构造初始 SIP INVITE。

## 哪些字段标明 MCPTT 业务？

下表中的 ICSI（IMS 通信业务标识）都是 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。四项均为必做项。

| 字段 | 写入内容 | 依据 |
| --- | --- | --- |
| Contact | 同时带 `g.3gpp.mcptt` 和 `g.3gpp.icsi-ref`；后一个标签取上述 ICSI 值。 | 第 3 项；RFC 3840 |
| Accept-Contact：MCPTT 特性 | 带 `g.3gpp.mcptt`，并带 `require` 和 `explicit`。 | 第 4 项；RFC 3841 |
| Accept-Contact：业务标识 | 带取上述 ICSI 值的 `g.3gpp.icsi-ref`；这项也带 `require` 和 `explicit`。 | 第 6 项；RFC 3841 |
| P-Preferred-Service | 带上述 ICSI，按 TS 24.229 编码。 | 第 5 项；RFC 6050 |

## 会话定时器一定要写吗？

第 7、8 项都是建议：`Supported` **宜**带 `timer`；客户端也**宜**按 RFC 4028 加入 `Session-Expires`。至于 `Session-Expires` 的 `refresher` 参数，标准**建议省略**；如果写出，取值**必须是 `uac`**。

本条规定初始请求怎样写，不据此判断会话定时器最终是否启用，也不能用一次请求中的 refresher 值判断最终由谁刷新。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.1 初始 INVITE 第 3–8 项。

相关：[请求目标、用户标识和优先级看哪些字段](chat-on-demand-invite-routing-and-priority.md)；[对照：按需预安排组呼的初始 INVITE](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)。
