# 预建立会话发起组呼：收到 INVITE 的 200 或控制侧 INFO，参与功能何时发 re-INVITE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.2。始发侧参与 MCPTT 功能（PF）处理预建立会话上的预安排组呼。这里区分三种消息：对先前 REFER 的 200、对出站组呼 INVITE 的响应、控制 MCPTT 功能（CF）发来的 INFO。

## 收到组呼 INVITE 的 200：与媒体面交互，按条件完成隐式归属

PF 收到 SIP INVITE 的 200 (OK) 响应。这不是 PF 先前给客户端 REFER 的最终响应。

须按 TS 24.380 与媒体面交互。若本节先前执行过 §9.2.2.2.12，还须按 §9.2.2.2.13 完成隐式归属；前一句的媒体面动作不以归属为条件。成功分支的入口明写 200 (OK)，其步骤 3) 用词为 2xx。（§10.1.1.3.1.2；对照对 REFER 的步骤 13)–14)；INVITE 的 200 分支引导句、步骤 1)–2) 及步骤 3) 开头）

## 优先组呼响应未带 Warning 149：在预建立会话内通知客户端

在该成功分支内，应答的组呼请求带有按 §6.3.2.1.8.4 为紧急或紧迫险情组呼填写的 Resource-Priority，且收到的 2xx 没有 §4.4 所述、文本中 mcptt-warn-code 为 149 的 Warning 头字段。

PF 须按 §6.3.2.1.8.5 生成预建立会话内的 SIP re-INVITE，再按 TS 24.229 发往 MCPTT 客户端。检查的是缺少特定的 149，而不是要求响应完全没有 Warning。若有 149，本步骤不触发；本条件本身不证明 INFO 已到。（§10.1.1.3.1.2；INVITE 的 200 分支步骤 3)、3)a)–b)，注 13）

## 注 13：同一种直接通知路径覆盖两种请求正文

查看发给 CF 的优先 INVITE；此处所述两例的 2xx 都没有提示将有后续 INFO。

第一例是 Resource-Priority 请求紧急或紧迫险情级别，但 `application/vnd.3gpp.mcptt-info+xml` 正文既没有 `<emergency-ind>` 也没有 `<imminentperil-ind>`；第二例是 INVITE 带 Resource-Priority，正文也含这两项指示之一。区分的是元素有无，注 13 没有把元素值为 true 写成步骤 3) 的附加条件。（§10.1.1.3.1.2；INVITE 的 200 分支注 13：第一例、第二例及共同的响应条件）

## 收到控制侧的 INFO：先向控制侧回 200，再向客户端发 re-INVITE

PF 收到来自 CF 的 SIP INFO，且该 INFO 位于紧急呼叫或紧迫险情呼叫的 SIP INVITE 所建立的对话内。注 14 所述场景中，先前来自客户端的 REFER 按 §6.3.2.1.8.4 填写了相应的 Resource-Priority，也请求了紧急或紧迫险情组呼。

PF 须按 TS 24.229 给 CF 回 200 (OK)，应答的是 INFO，并非另发 SIP ACK。随后须按 §6.3.2.1.8.5 生成面向客户端的 re-INVITE，再按 TS 24.229 在预建立会话内发给客户端。这里是对实际收到的 INFO 作处理，不是仅凭 Warning 就执行这条路径。（§10.1.1.3.1.2；收到控制功能 INFO 的引导句、步骤 1)–3) 及注 14）

## 步骤 19) 转发的 INVITE 收到错误：按条件取消隐式归属，并与媒体面交互

PF 收到对步骤 19) 的 INVITE 的 4xx、5xx 或 6xx。

若本流程先前调用过 §9.2.2.2.12，须执行 §9.2.2.2.14 的取消流程。PF 还须按 TS 24.380 与媒体面交互；这个要求不以调用过隐式归属为条件。不要把这个错误当作对早先 REFER 的响应。（§10.1.1.3.1.2；对步骤 19) INVITE 的错误响应分支，引导句及步骤 1)–2)）

## 适用边界

本节规定 PF 如何与媒体面交互、处理隐式归属，以及向客户端发信令；不能据此认定终端已收到通知或媒体已通。临时响应和 302 另有分支。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查完成或取消的是哪一条隐式归属记录。](../groups/complete-or-cancel-implicit-mcptt-group-affiliation.md)
- [对照按需会话，区分该分支的回包和会话标识映射。](handle-originating-on-demand-group-invite-response-at-participating-function.md)
- [转到客户端一侧，查看进行中的组呼如何处理带优先状态指示的 re-INVITE。](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)
- [回看给 REFER 的 200 与后续 INVITE 是两个流程节点](accept-pre-established-group-refer-and-build-controlling-side-invite.md)
- [查临时响应或 302 的独立处理](forward-location-and-handle-provisional-or-302-for-pre-established-group-call.md)
