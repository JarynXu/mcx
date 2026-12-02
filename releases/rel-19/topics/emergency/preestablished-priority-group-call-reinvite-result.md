# 预建立组呼：用 re-INVITE 判断优先呼叫结果

TS 24.379 V19.4.0 §6.2.8.1.16；客户端在已发 SIP REFER 指向的预建立会话中收到 re-INVITE，且该 REFER 请求紧急组呼或 imminent peril 组呼。

## 确认紧急组呼

适用条件：客户端的紧急组呼状态为 MEGC 2，收到的 mcptt-info XML 中 emergency-ind 缺失或为 true，且未包含 imminentperil-ind。

客户端尚未处于组紧急状态 MEG 2 时，须将该组的 MEG 设为 2；并须将紧急组呼状态 MEGC 设为 3。

依据：§6.2.8.1.16 步骤 1(a)（印刷页 83）。

## 确认紧急告警用另一项状态

适用条件：紧急组呼状态为 MEGC 2，且紧急告警状态为 MEA 2。

检查收到的 re-INVITE：alert-ind 为 true 或缺失时，须将 MEA 设为 3；为 false 时须将 MEA 设为 1。步骤 1(b) 没有要求步骤 1(a) 的字段条件也成立。

依据：§6.2.8.1.16 步骤 1(b)（印刷页 83）。

## 确认 imminent peril 组呼

适用条件：imminent peril 组呼状态为 MIGC 2，收到的 mcptt-info XML 中 imminentperil-ind 为 true 或缺失。

客户端须将 MIGC 设为 3，并将组 imminent peril 状态 MIG 设为 2。

依据：§6.2.8.1.16 步骤 2(a)（印刷页 83）。

## imminent peril 请求遇到组紧急状态

适用条件：imminent peril 组呼状态为 MIGC 2，收到的 re-INVITE 中 imminentperil-ind 为 false 且 emergency-ind 为 true。

客户端须把该组的紧急状态 MEG 设为 2。注解释这表示其 imminent peril 请求未获准，但按现有组的紧急级别参与。步骤 2(b) 未规定另改 MIGC 或 MIG。

依据：§6.2.8.1.16 步骤 2(b)（印刷页 83）；§6.2.8.1.16 NOTE（印刷页 84）。

状态和元素条件限本条。缺省指示不通用于其他 SIP 消息或分支，也不证明媒体已建立；注中的未归属只是一例。

[原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=84) · [结构化记录](preestablished-priority-group-call-reinvite-result.json)
