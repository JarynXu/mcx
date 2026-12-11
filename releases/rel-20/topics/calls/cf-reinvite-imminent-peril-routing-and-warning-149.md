# 控制功能何时转入紧迫险情流程，何时在 re-INVITE 的 200 中写 Warning 149？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）处理按需预安排 MCPTT 组会话的 SIP re-INVITE。下文的指示元素均属于收到的 re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 消息体。

## 组紧急状态为 false：收到紧迫险情指示，转入另一条款

请求处理走到第 9) 步，收到的 re-INVITE 含紧迫险情指示（`<imminentperil-ind>`），且该组的 in-progress emergency group state 为 `false`。

CF 须执行 §10.1.1.4.8，并跳过余下步骤。此处检查指示是否存在，第 9) 步没有要求该元素的值必须是 `true`。（§10.1.1.4.7；请求处理步骤 9)）

## 请求发起紧急告警，但未获授权

在生成 200 的步骤中，收到的 re-INVITE 的 `<alert-ind>` 为 `true`，且按 §6.3.3.1.13.1 判定，发起 MCPTT 紧急告警的请求未获授权。

CF 须按 §4.4 在 SIP 200 (OK) 的 Warning 头中写入警告文本 `149 SIP INFO request pending`。（§10.1.1.4.7；200 应答步骤 5)）

## 请求撤销紧急告警，但未获授权

在生成 200 的步骤中，收到的 re-INVITE 的 `<alert-ind>` 为 `false`，且按 §6.3.3.1.13.3 判定，撤销 MCPTT 紧急告警的请求未获授权。

CF 须按 §4.4 在 SIP 200 (OK) 的 Warning 头中写入 `149 SIP INFO request pending`。这里判断的是撤销告警的权限，不是撤销紧急组呼的权限。（§10.1.1.4.7；200 应答步骤 6)）

## 紧迫险情组呼已获授权，但组内有更高优先级的紧急呼叫

在生成 200 的步骤中，收到的 re-INVITE 的 `<imminentperil-ind>` 为 `true`，发起 MCPTT 紧迫险情组呼的请求已获授权，且该组的 in-progress emergency state 为 `true`。

CF 须按 §4.4 在 SIP 200 (OK) 的 Warning 头中写入 `149 SIP INFO request pending`。注 5 解释：拒绝的是请求中的紧迫险情呼叫诉求；请求本身仍按紧急级别的优先级获准。（§10.1.1.4.7；200 应答步骤 7)、注 5）

## 适用边界

请求处理第 9) 步规定何时转入 §10.1.1.4.8，不规定该条款如何处理。200 应答的第 5)–7) 步规定何时带警告；149 是警告文本的一部分，不是 SIP 响应状态码。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [带 149 的 200 发出后，哪一条 ACK 会触发后续处理？](cf-reinvite-ok-media-and-follow-up.md)
- [对比加入已有组呼时的 200：123 与 149 的条件不同](cf-ongoing-call-response-content.md)
