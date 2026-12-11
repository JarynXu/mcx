# 收到 183 Unconfirmed，控制功能什么时候给预安排组呼的邀请方回 200？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）收到对 §10.1.1.4.1 出站 INVITE 的 SIP 183（Session Progress）：183 的 P-Answer-State 为 `Unconfirmed`（RFC 4964）。同时，确认建呼定时器 TNG1 未运行，CF 支持媒体缓冲，且尚未给发起邀请的 MCPTT 客户端发送 SIP 最终响应。

## 生成 200，P-Answer-State 仍为 Unconfirmed

CF 须按 §6.3.3.2.3.2 生成对入站 INVITE 的 SIP 200 (OK)，按 §6.3.3.2.1 将对该 INVITE 中 SDP offer 的 SDP answer 放进响应，并把响应的 P-Answer-State 设为 `Unconfirmed`。发给邀请方的是 CF 生成的 200，不是转发收到的 183。（§10.1.1.4.2；步骤 15 之后的首个 183 分支引导句、动作 1)、3)、4)）

## 组成员数超过上限才触发此处的 122

预安排组的成员数大于 TS 24.481 所述的 `<on-network-max-participant-count>`。CF 须在该 200 中加入警告文本 `122 too many participants`。本项比较的是组成员数，不是已经应答的客户端数；仅与上限相等不满足这个条件。本版在此处将警告条款印作“4,4”。（§10.1.1.4.2；步骤 15 之后的首个 183 分支动作 2)）

## 紧急告警未获授权时附加 149

入站 INVITE 的 alert indication 为 `true`，且依 §6.3.3.1.13.1 判定，该请求未获 MCPTT 紧急告警授权。CF 须在 200 的 Warning 头中加入 §4.4 所述的 `149 SIP INFO request pending`。（§10.1.1.4.2；步骤 15 之后的首个 183 分支动作 5)）

## 请求紧迫险情而组内紧急状态已生效时也附加 149

收到的 INVITE 中，`application/vnd.3gpp.mcptt-info+xml` 正文的 `<imminentperil-ind>` 为 `true`，同时组的进行中紧急状态为 `true`。CF 须在同一个 200 的 Warning 头中加入 §4.4 所述的 `149 SIP INFO request pending`。这项判定看紧迫险情指示和组状态。（§10.1.1.4.2；步骤 15 之后的首个 183 分支动作 6)）

## 先完成相关用户面处理，再把 200 发往邀请方

CF 须按 TS 24.380 §6.3 与媒体面交互。注 11 说明，由此产生的用户面处理先完成；下一步才按 TS 24.229 把 200 发往发起邀请的 MCPTT 客户端。（§10.1.1.4.2；步骤 15 之后的首个 183 分支动作 7)、注 11、动作 8)）

## 用 NOTIFY 告知会议事件订阅者谁加入了组呼

CF 须按 §6.3.3.4 生成成员加入通知：发起邀请的 MCPTT 用户已加入组呼。收件人是订阅了会议事件包的 MCPTT 客户端，CF 须按 TS 24.229 向每个这样的客户端发送 SIP NOTIFY。组文档可能很大，注 12 允许用 RFC 4483 的内容间接引用方式通知。（§10.1.1.4.2；步骤 15 之后的首个 183 分支动作 9)、注 12、动作 10)）

## 适用边界

仅凭收到 183，不能判断是否应给邀请方回 200。200 中的 Unconfirmed 不能用来证明所有受邀成员均已应答。本段不规定媒体缓冲的实现方式。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [若 TNG1 正在运行且伙伴侧 183 指示有必需成员，查还须等待哪条应答](cf-required-members-progress-wait-for-group-answer.md)
