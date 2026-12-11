# 新预安排组呼收到 403：Warning 120 和 119 各指什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）收到预安排组呼的 SIP INVITE，判定目标组当前没有正在进行的 MCPTT 组呼；此前步骤没有拒绝该请求。

## 120：组归属检查未通过

步骤 14)a) 的 if 按下列顺序列出条件：

- i) 依 §6.3.6，MCPTT ID 对应的用户未归属来件 `<mcptt-request-uri>` 指定的组，且 `<remotely-initiated-call-request-ind>` 为 `false` 或缺省；
- ii) 来件 `<mcptt-calling-group-id>` 中的组标识不是组成组的 MCPTT 组 ID；
- iii) 来件没有紧急指示，也没有紧迫险情指示；**或**
- iv) 来件是已获授权的紧急组呼请求（§6.3.3.1.13.2）或已获授权的紧迫险情组呼请求（§6.3.3.1.13.5），且 `<mcptt-calling-user-id>` 所标识的用户依 §9.2.2.3.6 不具备隐式归属资格。

命中步骤 14)a) 时，CF 须返回 SIP 403 (Forbidden)，按 §4.4 将 Warning 头中的警告文本设为 `120 user is not affiliated to this group`，跳过其余步骤。i)、ii) 末尾是分号，没有写出同级连接词；iii) 末尾才明确写出 or。不能从这一段给 i) 至 iv) 补出唯一的布尔表达式。（§10.1.1.4.2，步骤 14)a)i) 至 iv) 及其 then 分支）

## 组成组的归属是谁核过的？

若 INVITE 针对临时组，或针对以预配置组为基础的组重组，注 5 说明：在 INVITE 被转给重组的控制功能前，组成组的非控制 MCPTT 功能已经确认了主叫用户对该组成组的归属。这说的是组成组的归属，不是对新组呼的发起授权。（§10.1.1.4.2，步骤 14)a)ii) 后的 NOTE 5）

## 119：用户无权发起这次预安排组会话

处理到 14)b)，若 MCPTT ID 对应的用户按 §6.3.5.4 无权发起该预安排组会话，CF 须返回 SIP 403 (Forbidden)，按 §4.4 将 Warning 头中的警告文本设为 `119 user is not authorised to initiate the group call`，跳过其余步骤。（§10.1.1.4.2，步骤 14)b)）

## 适用边界

两个分支的 SIP 状态码相同。不能仅凭 403 断言用户未归属，也不能仅凭已归属断言用户获准发起组呼。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [上一步：怎样判定目标组有没有正在进行的组呼？](cf-incoming-admission-group-session.md)
- [通过拒绝分支后，何时执行隐式归属、创建会话？](cf-new-call-admission-establish-session.md)
