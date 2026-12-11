# 正在进行的预安排组呼已满员：何时可移出参与者，何时返回 486？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）收到预安排组呼的 SIP INVITE，已判定目标组的组呼正在进行；来件执行到所述步骤，未被前序步骤拒绝。

## 先查 Resource-Priority，优待 SIP 请求是可选项

处理到 15)c) 时，CF 须检查入站 SIP INVITE 是否带有 `Resource-Priority` 头，可以按 TS 24.229 对该 SIP 请求作优先处理。这一步不决定移出哪名参与者。（§10.1.1.4.2，步骤 15)c)）

## 达到上限：本地策略允许移出一名参与者的条件

15)d) 的前提是已达到 TS 24.481 的 `<on-network-max-participant-count>`。若本地策略认定 INVITE 中 MCPTT ID 所标识的用户比会话内某个现有用户优先级高，CF 可以依 §10.1.1.4.4.3 移出一名参与者；15)d)i) 指示跳过下一项 15)d)ii)。原文用 `may remove`，没有要求一定移人，也没有指定移出优先级最低的用户。（§10.1.1.4.2，步骤 15)d)i)）

## 注 7：策略可参考哪些信息？

本地策略判断是否接纳一名用户加入已满员的会话时，可参考 TS 24.481 组文档中的 `<user-priority>`、`<participant-type>` 及该用户的其他信息，也可考虑 INVITE 是否带紧迫险情或紧急指示。这些是可用输入，注 7 没有给出排序公式。（§10.1.1.4.2，步骤 15)d)i) 后的 NOTE 7）

## 执行到 15)d)ii)：向始发网络发 486 / 122

会话已达到该上限，处理进入 15)d)ii)（未被上一步跳过）时，CF 须向始发网络返回 SIP 486 (Busy Here)，按 §4.4 将警告文本设为 `122 too many participants`，跳过其余步骤。（§10.1.1.4.2，步骤 15)d)ii)）

## 适用边界

有 Resource-Priority 头，或 INVITE 带紧急指示，都不单独保证用户能加入已满员的组呼。这里没有规定人数上限的具体数值。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [同一进入请求何时会因归属或加入权限收到 403？](cf-ongoing-call-admission-affiliation-and-authorization.md)
- [CF 先怎样判断目标组已有正在进行的会话？](cf-incoming-admission-group-session.md)
