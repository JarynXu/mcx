# 控制功能邀请组成员：紧急、紧迫险情和告警在 INVITE 里怎样区分？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.1.1 步骤 6 至 9。控制 MCPTT 功能向单个用户发起预安排组呼邀请。组当前所处的状态决定资源优先级；来件中的指示及告警授权决定相应正文内容。

## 组处于紧急状态：填写紧急组呼的资源优先级，另看来件是否带紧急指示

组的进行中紧急状态为 true。

控制功能须在出站 INVITE 的 `Resource-Priority` 头字段填写 §6.3.3.1.19 规定的紧急组呼值。若收到的 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中 `<emergency-ind>` 为 true，还须在出站 INVITE 的同类正文写入 `<emergency-ind>` = true。前者取决于组状态，后者还取决于来件。（§10.1.1.4.1.1；步骤 6)、6)a)、6)b)i)）

## 来件的紧急指示为真后，才进入这条告警判断

组处于紧急状态，且收到的 INVITE 的 MCPTT 信息正文中 `<emergency-ind>` 为 true。

若来件的 `<alert-ind>` 为 true，且按 §6.3.3.1.13.1 判定请求用户和 MCPTT 组均获准发起紧急告警，控制功能须按 §6.3.3.1.12 填写 `application/vnd.3gpp.mcptt-info+xml` 与 `application/vnd.3gpp.mcptt-location-info+xml` 两份正文。此判断不满足时，须把出站 `<alert-ind>` 设为 false。（§10.1.1.4.1.1；步骤 6)b)ii)，受 6) 与 6)b) 两层条件约束）

## 组的紧急和紧迫险情状态都为真：出站险情指示填 false

组的进行中紧急状态和进行中紧迫险情状态均为 true。

控制功能须在出站 MCPTT 信息正文中写入 `<imminentperil-ind>` = false。资源优先级仍按紧急组呼填写。这是步骤 6)c)，与步骤 6)b) 平级，不以收到 `<emergency-ind>` = true 为前提。（§10.1.1.4.1.1；步骤 6)、6)a)、6)c)）

## 组不处于紧急状态但处于紧迫险情状态：出站险情指示填 true

组的进行中紧急状态为 false，且进行中紧迫险情状态为 true。

控制功能须在 `Resource-Priority` 填写 §6.3.3.1.19 规定的紧迫险情组呼值，并在出站 MCPTT 信息正文中写入 `<imminentperil-ind>` = true。步骤 7) 依据的是组的两项状态，不要求来件已有该指示。（§10.1.1.4.1.1；步骤 7)、7)a)、7)b)）

## 发送给被叫网络

控制功能完成本次邀请的构造。

步骤 8) 为空（void）。步骤 9) 要求控制功能按 TS 24.229 [4] 向被叫网络发送 SIP INVITE，不是只在紧急或紧迫险情时发送。（§10.1.1.4.1.1；步骤 8)、9)）

## 适用边界

以下 true、false 区分组的进行中状态与 INVITE 中的指示值。修改出站消息的指示不是修改组状态；具体资源优先级值由 §6.3.3.1.19 规定。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照始发参与功能：按需组呼的别名、资源优先级和位置如何转发。](forward-alias-resource-priority-and-location-in-originating-group-invite.md)
- [沿请求追到被叫客户端：收到预安排组呼 INVITE 后怎样处理。](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
- [回看发给用户的邀请字段](address-prearranged-group-invite-to-user-at-controlling-function.md)
- [查看发出邀请后 PRACK 与成功应答如何处理](handle-invited-user-183-and-200-at-controlling-mcptt-function.md)
