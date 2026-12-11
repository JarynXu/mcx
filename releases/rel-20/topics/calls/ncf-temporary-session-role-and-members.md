# 控制功能接受或拒绝重组邀请后，谁负责邀请，受邀成员来自哪个组？

Rel‑20，TS 24.379 V20.1.0（Stage 3）§10.1.1.5.5。本过程开始时没有正在进行的预安排组会话，参与 MCPTT 功能向组的非控制 MCPTT 功能（NCF）发来 INVITE。在本节前置检查通过后，NCF 已向控制 MCPTT 功能（CF）发出另一条 INVITE。

**CF 返回 2xx。** NCF 开始担任非控制功能，按 TS 24.380 §6.5 与媒体面交互。它按 §6.3.5.5 确定要邀请哪些成员，再按 §10.1.1.5.1 对每个入选成员发起邀请（2xx 段步骤 3–5）。注 3 另指明：只要 MCPTT 组仍处于重组状态，媒体面的话权控制消息就包含 TS 24.380 所述的组重组指示。

**CF 返回其他最终响应。** NCF 仍要按 TS 24.229 朝 CF 发 ACK。本版在这个分支写作 `SIP ACK response`，与 2xx 分支使用的 `ACK request` 字样不同。接下来，原来的 NCF 改按 §10.1.1.4 担任控制功能，按 §6.3.4.1.2 邀请成员（非 2xx 最终响应段步骤 1–2）。

**邀请范围不随上述结果扩大。** 注 4 说明，不管 CF 接受还是拒绝，预安排组会话都继续发起，邀请范围限于归属该 NCF 的组的成员。这里说的是会话继续**发起**，并非保证呼叫已经建立。

## 适用边界

不能由 CF 的拒绝推断整个组会话停止发起，也不能由邀请范围推断哪些成员已成功加入。注 4 的原文是 `members of the group homed on the non-controlling MCPTT function of the group`；本注没有另列成员自身的归属网判据。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.5。

## 相关主题

- [控制功能返回 2xx 后，NCF 生成的 200 带哪些字段？](ncf-temporary-session-200-and-warning-148.md)
- [再区分受邀成员的应答](ncf-temporary-session-invitee-responses.md)
