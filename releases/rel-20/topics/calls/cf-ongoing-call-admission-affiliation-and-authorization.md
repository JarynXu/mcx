# 加入正在进行的预安排组呼：Warning 120、121 和隐式归属各对应哪一步？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）收到预安排组呼的 SIP INVITE，已判定目标组的组呼正在进行；来件执行到所述步骤，未被前序步骤拒绝。

## 403 / 120：组归属条件未通过

步骤 15)a) 把以下内容列在同一个 if 下：

- i) 依 §6.3.6，INVITE 中 MCPTT ID 所标识的用户未归属 `<mcptt-request-uri>` 中的组，且 `<remotely-initiated-call-request-ind>` 为 `false` 或缺省；
- ii) INVITE 的 `<mcptt-calling-group-id>` 中的组标识不是组成组的 MCPTT 组 ID；
- iii) INVITE 既未携带紧急指示，也未携带紧迫险情指示；**或**
- iv) INVITE 是已获授权的紧急组呼请求（§6.3.3.1.13.2）或已获授权的紧迫险情组呼请求（§6.3.3.1.13.5），且依 §9.2.2.3.6 判为不具备隐式归属资格。

命中此分支时，CF 须返回 SIP 403 (Forbidden)，按 §4.4 将 Warning 头的文本设为 `120 user is not affiliated to this group`，跳过其余步骤。i)、ii) 末尾只有分号，iii) 末尾写有 `or`；原文没有给出把这四项合为唯一布尔表达式所需的全部连接词。（§10.1.1.4.2，步骤 15)a)i) 至 iv) 及其 then 分支）

## 403 / 121：用户无权加入现有会话

处理到 15)b) 时，若 INVITE 中 MCPTT ID 所标识的用户按 §6.3.5.3 无权加入此预安排组会话，CF 须发送 SIP 403 (Forbidden)，按 §4.4 将 Warning 头的文本设为 `121 user is not authorised to join the group call`，跳过其余步骤。这里查的是加入权限。目标组没有进行中的组呼时，发起权限另见 14)b)。（§10.1.1.4.2，步骤 15)b)）

## 何时须执行隐式归属？

15)e) 依原句顺序列出：来件包含已获授权的紧急组呼请求（§6.3.3.1.13.2）**或**已获授权的紧迫险情组呼请求（§6.3.3.1.13.5），**或** `<remotely-initiated-call-request-ind>` 为 `true`，**且** MCPTT 用户依 15)a)iv) 所指的判定，具备对该组的隐式归属资格。

命中 15)e) 时，CF 须依 §9.2.2.3.7 执行隐式归属。15)a)iv) 提到“不具备资格”，15)e) 引用同一判定时要求“具备资格”。不能把该引用理解为必须先命中 403，也不能给 15)e) 中未加括号的 `or`、`and` 自行指定分组。（§10.1.1.4.2，步骤 15)e) 对 15)a)iv) 的回指）

## 适用边界

Warning 120 说明归属检查的拒绝，121 说明加入权限的拒绝。通过 15)b) 仍会遇到 15)c) 和 d) 的优先级、容量处理，并非已经接入会话。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [已有会话满员时，CF 可移出谁、何时返回 486？](cf-ongoing-call-admission-capacity-and-priority.md)
- [没有现有组呼时，对照发起权限及 Warning 119。](cf-new-call-admission-affiliation-and-authorization.md)
