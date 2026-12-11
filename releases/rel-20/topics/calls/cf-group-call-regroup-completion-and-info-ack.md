# 组重组时 CF 何时告诉媒体面已收齐最终响应？邀请方的 ACK 又何时触发后续处理？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。预安排组呼的控制 MCPTT 功能（CF）在本条末尾检查两类事件。涉及组成组的判断用于通知媒体面。末段另列 ACK 的条件，不以发生组重组为前提。

## 组成组的最终响应与预期的话权 INFO 都须收齐

发给组控制功能的 SIP INVITE 中，组标识为 TGI 或基于预配置组进行重组所得的组标识，且 CF 已按 §10.1.1.4.1.2 邀请组成组。承载这些组成组的所有非控制 MCPTT 功能都已对发给它们的 INVITE 返回 2xx、3xx、4xx、5xx 或 6xx，并且所有预期带有话权请求的 SIP INFO 都已到达。CF 须向媒体面指示已收到所有最终响应。这里检查的是最终响应是否到齐，并不要求它们全是 2xx。（§10.1.1.4.2；组成组收尾段，起句、条件 1)–2) 及其后动作）

## 怎样判断应当期待一条话权 INFO？

发给某组成组非控制 MCPTT 功能的 INVITE 收到 200 OK，响应里的 `application/vnd.3gpp.mcptt-info+xml` 正文把 `<floor-state>` 置为 `floor-taken`。注 17 说明，CF 此时预期该非控制功能会发送带话权请求的 SIP INFO；这条 200 还不能算作已收到 INFO。（§10.1.1.4.2；注 17）

## 检查的是邀请方所确认的 200，不是 ACK 的 Warning

CF 收到了对其朝邀请方 MCPTT 客户端发送的 SIP 200 OK 的 ACK，且该 200 的 Warning 头按 §4.4 带有警告文本 `149 SIP INFO request pending`。CF 须执行 §6.3.3.1.18。这个末段的接收对象和前面的组成组判断不同。（§10.1.1.4.2；注 17 后的 ACK 段）

## 适用边界

不能仅凭组成组均回了最终响应就宣告 INFO 已收齐，也不能从任意一条 ACK 推断应执行 §6.3.3.1.18。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查看控制功能何时邀请组成组](cf-new-call-regroup-invites-and-response.md)
- [对照加入已有组呼的步骤 15)q)：也是检查 ACK 所确认的 200 是否带 149](cf-ongoing-call-response-delivery.md)
