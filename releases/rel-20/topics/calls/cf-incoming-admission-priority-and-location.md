# 控制功能收到组呼邀请：哪些优先级检查会回 403，何时可以记下位置？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）处理收到的预安排组呼 SIP INVITE。下列分支位于步骤 10) 至 13)；已经拒绝并结束处理的请求不会继续走到位置处理。

## 发起紧急组呼未获授权

若按 §6.3.3.1.13.2 判定来件中的 MCPTT 紧急组呼请求未获授权，CF 须按 §6.3.3.1.14 以 SIP 403 (Forbidden) 拒绝 INVITE，按 TS 24.229 发送响应并跳过后续步骤。（§10.1.1.4.2，步骤 10)a)、b)）

## 发起紧迫险情组呼未获授权

若按 §6.3.3.1.13.5 判定来件中的 MCPTT 紧迫险情组呼请求未获授权，CF 须以 SIP 403 (Forbidden) 拒绝 INVITE。响应须包含附录 F.1 规定的 `application/vnd.3gpp.mcptt-info+xml` 正文，在 `<mcpttinfo>` 的子元素 `<mcptt-Params>` 内将 `<imminentperil-ind>` 设为 `false`；随后按 TS 24.229 发送响应并跳过后续步骤。（§10.1.1.4.2，步骤 11)a)、b)）

## 紧急呼叫的 Resource-Priority 与来件、组状态不符

若 INVITE 含 `Resource-Priority` 头且值为紧急呼叫所用的值，来件未携带紧急指示（`<emergency-ind>`），且组当前的紧急状态为 `false`，CF 须以 SIP 403 (Forbidden) 拒绝 INVITE，跳过后续步骤。（§10.1.1.4.2，步骤 12)、12)a)）

## 紧迫险情呼叫的 Resource-Priority 与来件、组状态不符

若 INVITE 含 `Resource-Priority` 头且值为紧迫险情呼叫所用的值，来件未携带紧迫险情指示（`<imminentperil-ind>`），且组当前的紧迫险情状态为 `false`，CF 须以 SIP 403 (Forbidden) 拒绝 INVITE，跳过后续步骤。（§10.1.1.4.2，步骤 12)、12)b)）

## 来件带位置报告，控制功能可以记下位置

若 INVITE 含 `application/vnd.3gpp.mcptt-location-info+xml` 正文，且其 `<location-info>` 根元素内含 `<Report>` 元素，CF 可以记下该根元素内的位置信息。规范在此用的是 can，不要求每次保存，也未规定保存期限。（§10.1.1.4.2，步骤 13)）

## 适用边界

步骤 12) 判断的是来件缺少对应指示，不是指示存在但值为 false。缺少某个拒绝条件，只能排除该分支，不能推出必须接受呼叫。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [控制功能先如何判断组呼是否正在进行？](cf-incoming-admission-group-session.md)
- [另一个方向：控制功能邀请用户时，出站 INVITE 怎样填优先级和状态？](set-priority-and-alert-in-user-invite-at-controlling-mcptt-function.md)
