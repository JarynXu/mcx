# 预建立聊天组呼的 REFER 发出前，客户端还须填哪些 SIP 头？

这些字段写在客户端发出的 REFER 上，区别于资源列表正文中 SIP URI 携带的参数。

| REFER 头字段 | 须填什么 |
|---|---|
| `P-Preferred-Service` | 按 RFC 6050 指定 MCPTT 的 ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`，编码按 TS 24.229（步骤 8）。 |
| `Supported`、`Refer-Sub` | 按 RFC 4488，在前者加入选项标签 `norefersub`，后者填 `false`。两个要求同时适用（步骤 9）。 |
| `Target-Dialog` | 按 RFC 4538 标识本次使用的预建立会话（步骤 10）。 |
| `Contact` | 按 RFC 3840 携带媒体特性标签 `g.3gpp.mcptt`（步骤 11）。 |

客户端随后须按 TS 24.229 发出 REFER（步骤 12）。发出请求不等于聊天组呼已经加入成功。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.2.1 步骤 8–12。另见[REFER 寻址与资源列表](chat-preest-refer-eligibility-and-addressing.md)、[紧急权限与优先级](chat-preest-refer-priority-permission-and-state.md)，以及[收到 REFER 响应或会话内 re-INVITE 后如何处理](chat-preest-refer-result-reinvite-and-release.md)。
