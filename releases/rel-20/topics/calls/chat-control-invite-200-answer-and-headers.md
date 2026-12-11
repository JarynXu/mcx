# 按需聊天组呼获准建立或加入时，控制功能怎样填写 INVITE 的 200 OK？

控制 MCPTT 功能接受这条 INVITE 时，须按 TS 24.229 生成 **200 (OK)**。这是对呼叫请求的成功响应；个别优先业务未获准时，这个 200 仍可能需要[带上 Warning 149](chat-control-invite-warning-149-ack-and-notify.md)。

| 200 中的位置 | 控制功能怎样填 |
|---|---|
| SDP answer | 须按 TS 24.229 和 §6.3.3.2.1 的补充规定加入 answer。步骤 17 明列一项例外：若在其所指的 **13)a) 或 14)a)** 已执行 §6.3.3.1.8 的流程，本步不再要求携带 answer。这不是禁止携带，也不是见过任意 SIP UPDATE 就可省略。 |
| `Session-Expires` | 按 RFC 4028，**建议**加入这个头并开始监督 SIP 会话；建议省略 `refresher` 参数。若填写该参数，值**必须**是 `uac`。 |
| `Require` 与 `Supported` | `Require` **须**含 `timer`；`Supported` **须**含 `tdialog`（RFC 4538）。`Session-Expires` 属于建议项，不改变这两项要求。 |
| `Contact` | 须含 `g.3gpp.mcptt`、值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref`、MCPTT 会话标识，以及媒体特性标签 `isfocus`。 |

步骤 24、25 要求先按 TS 24.380 与媒体面交互，再按 TS 24.229 将 200 发给 MCPTT 客户端；生成响应不等于已经发送。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.1 步骤 16–21、24–25。步骤 17 的交叉引用按本版原文保留。
