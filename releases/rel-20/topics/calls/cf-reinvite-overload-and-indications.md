# 控制功能收到按需组会话的 re-INVITE：哪两个字段表示险情，何时可以返回 500？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到 SIP re-INVITE，来件的 MCPTT 会话标识指向按需建立的预安排 MCPTT 组会话。

## 紧急和紧迫险情各有一个 XML 元素

在本条中，来件正文类型为 `application/vnd.3gpp.mcptt-info+xml` 时，“紧急指示”指该正文的 `<emergency-ind>` 元素，“紧迫险情指示”指 `<imminentperil-ind>` 元素。开头两项定义写的是 SIP INVITE；标题和紧接其后的接收流程写的是 SIP re-INVITE。（§10.1.1.4.7；开头定义 1)、2) 及步骤前引导句）

## 资源或拥塞问题：500 可选，Retry-After 也可选

如果 CF 因资源不足而无法处理请求，或存在拥塞风险，CF 可以用 SIP 500 (Server Internal Error) 拒绝该 re-INVITE，不再执行其余步骤。返回 500 时，CF 可以按 RFC 3261 加入 `Retry-After` 响应头。（§10.1.1.4.7；步骤 1)）

## 紧急指示为 true 时仍可选择接受

在上述资源或拥塞情形下，如果 re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中 `<emergency-ind>` 为 `true`，注 1 说明 CF 可以选择接受，不要求一律放行。注 1 没有把同一说明扩展到紧迫险情指示。（§10.1.1.4.7；步骤 1) 后注 1）

## 适用边界

注 1 只说明过载处的选择，不能用它代替后续对请求及发起权限的检查。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [继续查：元素出现时如何校验，哪些未授权请求须回 403？](cf-reinvite-urgency-authorization.md)
- [对照另一种请求：用 INVITE 重新加入组呼时的入口和过载条件](cf-rejoin-target-overload-and-sdp.md)
