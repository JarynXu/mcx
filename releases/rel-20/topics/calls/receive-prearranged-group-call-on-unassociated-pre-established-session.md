# 预建立会话尚未关联呼叫：被叫收到预安排组呼 re-INVITE，按哪节处理？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.2.2。这里的 terminating 指组呼的被叫客户端，不是结束呼叫。会话已经预建立，收到请求时尚未关联 MCPTT 呼叫。

## 收到请求和生成响应，都沿用同一套被叫流程

客户端在尚未关联 MCPTT 呼叫的预建立会话内收到 SIP re-INVITE，或正为该请求生成 SIP 响应。

两种情形均须遵循 §10.1.1.2.1.2 的被叫流程（shall）。这不是先退出预建立会话再发起一通按需呼叫。（§10.1.1.2.2.2；正文唯一的规范性段落：收到请求或生成其响应时适用的条款）

## 读被引用条款时，把请求名换成 re-INVITE

按 §10.1.1.2.2.2 的引用阅读 §10.1.1.2.1.2。

注说明：凡出现 `SIP INVITE request`，在此场景均按 `SIP re-INVITE request` 理解。这是读法替换，不是另发一次初始 INVITE。（§10.1.1.2.2.2；正文后的 NOTE：§10.1.1.2.1.2 中请求名称的替换）

## 适用边界

本节规定被叫如何处理请求和生成响应，不表示客户端一定接听，也不能据此认定媒体已经激活。已有组呼中的优先状态变更是另一种场景，不能只看请求名都是 re-INVITE。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [转到被引用的 §10.1.1.2.1.2：查看拒接条件、紧急状态与接听方式。](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
- [对照已有预安排组呼中的 re-INVITE：更新紧急或紧迫险情状态。](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)
- [查发起端如何构造预建立组呼 REFER](originate-prearranged-group-call-over-pre-established-session-at-client.md)
- [查终端退出或收到 BYE 时走哪条流程](leave-prearranged-mcptt-group-call-or-receive-bye-at-client.md)
