# 预安排组呼：TNG1 到期还缺 200，或运行中收到失败响应，控制功能何时转入定时器过程？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）处理预安排组呼。TNG1 是确认建呼定时器；这两项判断针对已归属且被标为 `<on-network-required>` 的组成员（见 TS 24.481）。

## TNG1 到期时，看指定成员的 200 OK 是否都已收到

TNG1 已到期，CF 发给上述成员的 SIP INVITE 仍有尚未收到的 200 OK。CF 须执行 §6.3.3.3 规定的过程。到期本身不是这一项的全部条件。（§10.1.1.4.2；注 16 后，TNG1 到期段）

## TNG1 仍在运行时，看失败响应来自谁

TNG1 仍在运行，CF 收到上述某个成员发来的 SIP 4xx、5xx 或 6xx 最终响应。CF 须执行 §6.3.3.3 中的相关过程；这项触发不要求先等 TNG1 到期。（§10.1.1.4.2；紧接到期段的 TNG1 运行中失败响应段）

## 适用边界

这两段没有指定 CF 向邀请方返回哪个 SIP 状态码，不能把任意受邀客户端的失败都套入这两项。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [TNG1 未运行且已收到的 200 数量恰等于启动门槛时，查看另一组失败处理条件](cf-group-call-member-failure-at-minimum.md)
- [查看新组呼启动 TNG1 的条件](cf-new-call-regroup-member-admission-and-tng1.md)
