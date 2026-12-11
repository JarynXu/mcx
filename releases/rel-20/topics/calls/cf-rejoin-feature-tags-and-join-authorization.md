# 组呼重入时，哪种 403 指向 Accept-Contact，哪种带有 Warning 121？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.5.1。控制 MCPTT 功能（CF）收到重入预安排组呼的 SIP INVITE，Request-URI 带有目标 MCPTT 会话标识。以下处理以请求已通过此前的会话和媒体检查为前提。

## 缺少任一规定的特性标签，返回 403 并停止

Accept-Contact 未包含媒体特性标签 `g.3gpp.mcptt`，或未包含值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` 媒体特性标签。CF 必须用 SIP 403 (Forbidden) 拒绝请求，不再执行其余步骤。步骤 4) 没有指定 Warning 121。（§10.1.1.4.5.1；步骤 4)a)、b)）

## 发起者的 MCPTT ID 与 Request-URI 中的会话标识用途不同

请求通过 Accept-Contact 检查。CF 必须确定发起用户的 MCPTT ID；下一步用此 ID 所标识的用户来判断加入权限。Request-URI 中的会话标识指向要重入的会话。（§10.1.1.4.5.1；引导句、步骤 5)–6)）

## 用户没有加入权限，返回带 Warning 121 的 403

CF 已确定发起用户的 MCPTT ID；按 §6.3.5.3，该用户未获准加入此预安排组会话。CF 必须返回 SIP 403 (Forbidden)，按 §4.4 在响应的 Warning 头中写入 `121 user is not authorised to join the group call`。用户有加入权限时，继续后续步骤。（§10.1.1.4.5.1；步骤 5)–6)）

## 通过加入授权检查后，转到初始 INVITE 的接收处理

请求通过此前检查，发起用户有权加入此预安排组会话。CF 必须执行 §6.3.3.2.2 规定的接收初始 SIP INVITE 时的动作。检查到这一步并不表示重入已经完成。（§10.1.1.4.5.1；步骤 6)–7)）

## 适用边界

不能只凭 403 状态码断定用户没有加入权限；这几个步骤也不指定 CF 必须从哪个 SIP 头确定发起用户的 MCPTT ID。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [回看重入 INVITE 的入口、会话和媒体检查](cf-rejoin-target-overload-and-sdp.md)
- [对照另一流程：处理加入正在进行的预安排组呼时的权限和归属](cf-ongoing-call-admission-affiliation-and-authorization.md)
