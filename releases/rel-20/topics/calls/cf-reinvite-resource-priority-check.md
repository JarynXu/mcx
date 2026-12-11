# re-INVITE 已带 Resource-Priority，控制功能要同时看哪些条件才回 403？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到 SIP re-INVITE，来件的 MCPTT 会话标识指向按需建立的预安排 MCPTT 组会话。请求处理到步骤 5)，且收到的 re-INVITE 含有 `Resource-Priority` 头。

## 紧急优先级：缺少紧急指示，且组当前不处于紧急状态

如果头值是紧急呼叫所用的值，来件不含紧急指示（`<emergency-ind>`），且组当前的紧急状态为 `false`，CF 必须用 SIP 403 (Forbidden) 拒绝 re-INVITE，跳过其余步骤。（§10.1.1.4.7；步骤 5)、5)a)）

## 紧迫险情优先级：缺少紧迫险情指示，且组当前不处于紧迫险情状态

如果头值是紧迫险情呼叫所用的值，来件不含紧迫险情指示（`<imminentperil-ind>`），且组当前的紧迫险情状态为 `false`，CF 必须用 SIP 403 (Forbidden) 拒绝请求，跳过其余步骤。本项的拒绝动作原文写 SIP INVITE，同一步骤的前提和本条标题写 SIP re-INVITE。（§10.1.1.4.7；步骤 5)、5)b)）

## 适用边界

“缺少指示”不等于“元素存在、值为 false”。步骤 5) 规定符合条件就拒绝，没有要求改写头值；某项拒绝条件不成立也不等于必须接受整个请求。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [区分另一种 403：发起紧急或紧迫险情呼叫未获授权](cf-reinvite-urgency-authorization.md)
- [对照收到初始 INVITE 时的 Resource-Priority 检查](cf-incoming-admission-priority-and-location.md)
