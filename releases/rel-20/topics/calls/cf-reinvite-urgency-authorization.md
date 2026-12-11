# 控制功能如何校验 re-INVITE 的紧急指示？哪种未授权响应须把紧迫险情指示写成 false？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到 SIP re-INVITE，来件的 MCPTT 会话标识指向按需建立的预安排 MCPTT 组会话。以下是请求到达步骤 2) 至 4) 时的处理。

## 任一 XML 指示出现就要校验，不要求其值为 true

如果 re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文含 `<emergency-ind>` 或 `<imminentperil-ind>`，CF 必须按 §6.3.3.1.17 校验请求。此处看元素是否出现；元素出现且值为 `false` 也满足这项条件。（§10.1.1.4.7；步骤 2)）

## 发起紧急呼叫未获授权：按 §6.3.3.1.14 拒绝

如果来件含发起 MCPTT 紧急呼叫的请求，且按 §6.3.3.1.13.2 判定未获授权，CF 必须按 §6.3.3.1.14 用 SIP 403 (Forbidden) 拒绝 re-INVITE，按 3GPP TS 24.229 发送响应，并跳过其余步骤。（§10.1.1.4.7；步骤 3)、3)a)、b)）

## 紧迫险情组呼未获授权：403 正文把指示设为 false

如果来件为 MCPTT 紧迫险情组呼携带值为 `true` 的紧迫险情指示，且按 §6.3.3.1.13.6 判定该组呼请求未获授权，CF 必须用 SIP 403 (Forbidden) 拒绝 re-INVITE。按附录 F.1，响应须带 `application/vnd.3gpp.mcptt-info+xml` 正文，在 `<mcpttinfo>` 下的 `<mcptt-Params>` 内把 `<imminentperil-ind>` 设为 `false`；随后按 3GPP TS 24.229 发送响应，跳过其余步骤。（§10.1.1.4.7；步骤 4)、4)a)、b)）

## 适用边界

校验请求和判断发起权限是两个步骤。步骤 3) 转引自己的紧急呼叫拒绝规则；不要把步骤 4) 的紧迫险情响应正文套到步骤 3)。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [先辨明两种指示及过载时的选择](cf-reinvite-overload-and-indications.md)
- [另查：什么样的 Resource-Priority 不一致也会回 403？](cf-reinvite-resource-priority-check.md)
