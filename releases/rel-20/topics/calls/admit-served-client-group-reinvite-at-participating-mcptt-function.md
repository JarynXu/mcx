# 组呼中的 re-INVITE 到达参与功能：什么时候可以回 500，什么时候必须回 488？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.3。参与 MCPTT 功能（PF）收到其服务的客户端发来的 SIP re-INVITE，所指会话是按需建立的预安排 MCPTT 组会话或预建立会话。两类会话均适用以下入口检查。

## 资源不足或有拥塞风险：可以拒绝，Retry-After 不是必填

PF 因资源不足而无法处理请求，或者存在拥塞风险。

PF 可以用 SIP 500 (Server Internal Error) 拒绝本次 re-INVITE。选择该拒绝路径时，后续步骤不再执行；500 响应可以按 RFC 3261 携带 Retry-After，不要求一定携带。（§10.1.1.3.1.3；适用会话及步骤 1)）

## 紧急指示为 true：PF 仍可选择接受，不是必须放行

在步骤 1) 的资源或拥塞判断中，re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文含 `<emergency-ind>` 且值为 `true`。

注 1 说明 PF 可选择接受请求。注中点名的是紧急指示，没有把紧迫险情指示列为这一例外的条件，也没有另列优先呼叫授权判断。这不是免做后续媒体检查。（§10.1.1.3.1.3；步骤 1) 后的注 1）

## 媒体参数可接受，并且提供 MCPTT 话音编解码器，才继续

PF 已进入步骤 2)，检查收到的 SDP offer。

PF 须同时检查媒体参数是否可接受、offer 是否提供 MCPTT 话音编解码器。任一项不满足，拒绝该 re-INVITE 并回 SIP 488 (Not Acceptable Here)；两项均满足才继续。只看到有话音编解码器，不足以判定通过。（§10.1.1.3.1.3；步骤 2) 的媒体参数与编解码器联合条件、488 和 otherwise）

## 已关联组会话的预建立会话：与先前协商作比较的是哪两段？

这个 re-INVITE 在一个已关联 MCPTT 组会话的预建立会话内收到。

注 2 预期，offer 中 MCPTT 话音媒体流的媒体级段，以及媒体话权控制实体的媒体级段，都与现有预建立会话中已协商的相应段一致。它说的是这两段的预期，不是要求整份 SDP 逐字相同，也未另设“任一字节不同就回 488”的规则。（§10.1.1.3.1.3；步骤 2) 后的注 2）

## 适用边界

本节的对象是已有会话中的 re-INVITE，不是发起组呼的初始 INVITE 或 REFER。通过入口检查只表示继续处理，不能据此判断组呼成功或媒体已通。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照另一入口：初次发起按需组呼的 INVITE 有哪些拒绝条件？](admit-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [查客户端在已有组呼内发起紧急或紧迫险情升级时，re-INVITE 如何构造。](upgrade-ongoing-prearranged-mcptt-group-call-to-emergency-or-imminent-peril.md)
- [通过检查后，查出站 re-INVITE 的 SDP 和头字段](forward-client-reinvite-with-session-specific-sdp-at-participating-function.md)
- [区分本地入口拒绝和收到的 403 响应](return-success-or-forbidden-for-served-client-group-reinvite-at-pf.md)
