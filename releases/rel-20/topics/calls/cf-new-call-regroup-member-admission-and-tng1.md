# 目标是 MCPTT 组 ID 时，哪些成员条件会让新组呼返回 480，何时才启动 TNG1？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2 步骤 14)g)i)–ii)。预安排 MCPTT 组呼尚未进行，控制 MCPTT 功能（CF）处理入站 SIP INVITE，请求中的目标组标识是 MCPTT 组 ID。

## 先确定应邀请的成员

收到的是发给该组控制功能的 SIP INVITE。

CF 须按 §6.3.5.5 确定应邀请哪些成员参加这次预安排组呼。确定名单不等于已经发出逐个成员的邀请。（§10.1.1.4.2；步骤 14)g)i) 首句）

## 已附属人数不足，或有必须附属的成员尚未附属：480 / 112

按 TS 24.481 组文档检查两项，任一成立即可：A）本组已附属成员数严格低于 `<on-network-minimum-number-of-affiliated-members>` 的值；B）组文档中存在 `<on-network-affiliation-to-group-required>` 指定的成员尚未附属。

CF 须向发起该组会话的 MCPTT 客户端发送 SIP 480 (Temporarily Unavailable)，按 §4.4 将 Warning 字段的文本设为 `112 group call abandoned due to required group members not part of the group session`，并跳过全部后续步骤。人数刚好达到门槛时，A 不成立；只要 B 成立，仍须拒绝。（§10.1.1.4.2；步骤 14)g)i)A)、B) 及其共同的 then 分支）

## 通过成员检查不等于一定启动 TNG1

本次请求未在 14)g)i) 被拒绝，流程到达 14)g)ii)。

只有按 §6.3.3.3 的条件需要启动时，CF 才须启动 TNG1（确认式呼叫建立定时器）。本步没有规定定时器时长。（§10.1.1.4.2；步骤 14)g)ii)）

## 适用边界

本页覆盖到 14)g)ii)，不代替 §6.3.5.5 的成员选择过程或 §6.3.3.3 对定时器的规定。Warning 112 是该分支的文本，不是 SIP 状态码。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照重组邀请：组成组服务器收到 INVITE，发起邀请的非控制功能收到 200 OK](cf-new-call-regroup-invites-and-response.md)
- [核对控制功能怎样从入站 INVITE 识别主叫用户和目标组](cf-incoming-intake-users-group-and-progress.md)
