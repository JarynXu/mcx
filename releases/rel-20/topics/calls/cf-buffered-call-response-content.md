# 支持媒体缓冲的预安排组呼何时生成 200 OK，响应中的 122、149 各说明什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）收到对 §10.1.1.4.1 所述 SIP INVITE 的 200 OK。此时 TNG1 未运行；CF 本地统计的、从受邀成员收到的 200 OK 数量等于组文档的 `<on-network-minimum-number-to-start>`；CF 支持媒体缓冲，且尚未向发起邀请的 MCPTT 客户端发送 SIP 最终响应。五项条件同时成立，CF 按本地策略处理。

## 生成最终响应，回答发起邀请方的 SDP offer

CF 须按 §6.3.3.2.3 为来件 INVITE 生成 200 OK，按 §6.3.3.2.1 在这个响应里放入对来件 SDP offer 的 SDP answer。触发本分支的是受邀侧回来的 200；这里新生成的 200 回答的是发起方的 INVITE。（§10.1.1.4.2；TNG1 未运行且支持媒体缓冲段，触发条件 1)–5)、本地策略动作 1)、3)）

## 组超过人数上限以致未能邀请全部成员时，200 带 122

预安排 MCPTT 组超过 TS 24.481 所述的 `<max-participant-count>`，因此未能邀请全部成员。CF 须按 §4.4 在 200 OK 中加入警告文本 `122 too many participants`。这里报告的是邀请范围受限，SIP 最终响应仍为 200。（§10.1.1.4.2；TNG1 未运行且支持媒体缓冲段，本地策略动作 2)）

## 请求紧急告警但未获授权时，200 带 149

SIP INVITE 的告警指示为 `true`，且按 §6.3.3.1.13.1 判定，这次 MCPTT 紧急告警请求未获授权。CF 须按 §4.4 在 200 OK 的 Warning 头中加入 `149 SIP INFO request pending`。（§10.1.1.4.2；TNG1 未运行且支持媒体缓冲段，本地策略动作 4)）

## 请求紧迫险情呼叫而组紧急状态已为真时，200 也带 149

收到的 SIP INVITE 带有 `application/vnd.3gpp.mcptt-info+xml` 消息体，其中 `<imminentperil-ind>` 为 `true`，且该组的进行中紧急状态为 `true`。CF 须按 §4.4 在 200 OK 的 Warning 头中加入 `149 SIP INFO request pending`。（§10.1.1.4.2；TNG1 未运行且支持媒体缓冲段，本地策略动作 5)）

## 适用边界

本段没有把计数条件写成“大于或等于”，也没有要求所有受邀成员都应答。它不说明 TNG1 为何未运行，亦未要求据此确认当前已有媒体被缓存。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查看媒体处理、向邀请方发 200 与成员加入通知的顺序](cf-buffered-call-response-delivery.md)
