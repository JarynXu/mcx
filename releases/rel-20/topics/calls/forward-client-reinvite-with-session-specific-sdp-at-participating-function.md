# 参与功能转发客户端的 re-INVITE：SDP 依据来件还是已有协商？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.3。为客户端服务的参与 MCPTT 功能（PF）收到针对按需预安排组会话或预建立会话的 SIP re-INVITE，处理已到构造出站请求的步骤。

## 生成出站 re-INVITE，把始发用户的 MCPTT ID 写进业务正文

PF 继续处理来自其所服务客户端的 re-INVITE。

按 §6.3.2.1.9 生成出站 SIP re-INVITE；在 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-calling-user-id>` 写入始发用户的 MCPTT ID。字段要求所在的步骤 4) 原文写作“SIP INVITE request”，步骤 3) 和转发步骤 8) 指定的请求都是 re-INVITE。（§10.1.1.3.1.3；步骤 3)、4)，对照步骤 8)）

## 按需会话：以收到的 re-INVITE 的 offer 为依据

来件是在按需会话内收到的 SIP re-INVITE。

PF 须在出站 re-INVITE 中带上 SDP offer，以收到的 re-INVITE 中的 SDP offer 为依据，按 §6.3.2.1.1 构造。这里写的是“基于”来件，没有要求把 SDP 原样复制。（§10.1.1.3.1.3；步骤 5)）

## 预建立会话：以该会话先前协商的 SDP 为依据

来件是在预建立会话内收到的 SIP re-INVITE。

PF 须在出站 re-INVITE 中带上 SDP offer，以这条预建立会话先前协商的 SDP 为依据，按 §6.3.2.1.1.2 构造。这与按需分支以本次来件的 offer 为依据不同。（§10.1.1.3.1.3；步骤 6)，对照步骤 5)）

## 来件有 Resource-Priority：PF 按来值填写，控制功能判断有效性

收到的 re-INVITE 含 `Resource-Priority` 头字段。

PF 须在出站请求中包含同名头，内容与来件该头相同。注 3 把该字段有效性的判断交给控制 MCPTT 功能（CF）。（§10.1.1.3.1.3；步骤 7)、注 3）

## 字段处理后转发，不以 Resource-Priority 存在为前提

PF 已走到本节的转发步骤。

PF 须按 TS 24.229 [4] 转发 SIP re-INVITE。步骤 7) 中“来件含 Resource-Priority”的条件只管该头，不是步骤 8) 转发的额外条件。（§10.1.1.3.1.3；步骤 7) 的条件、独立的步骤 8)）

## 适用边界

本条说明 PF 如何生成并转发请求。这里写的是 SDP offer 的依据，不是媒体协商结果；转发 Resource-Priority 不等于认可其有效性。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看请求从哪里来：用户要求升级组呼时，客户端怎样构造与发送 re-INVITE。](upgrade-ongoing-prearranged-mcptt-group-call-to-emergency-or-imminent-peril.md)
- [对照初始按需组呼 INVITE 的业务字段与优先级转发，不要与会话中的 re-INVITE 混用。](forward-alias-resource-priority-and-location-in-originating-group-invite.md)
- [回看哪些客户端 re-INVITE 会被拒绝](admit-served-client-group-reinvite-at-participating-mcptt-function.md)
- [查上游收到重邀后返回 2xx 或 403 的处理](return-success-or-forbidden-for-served-client-group-reinvite-at-pf.md)
