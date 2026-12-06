# 预建立组呼：参与功能何时转发位置，收到临时响应或 302 又做什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.2。为主叫服务的参与 MCPTT 功能（PF）处理预建立会话中的预安排组呼。入站请求是客户端的 REFER；PF 另行生成并发出 INVITE。下述临时响应和 302 都是针对这条 INVITE，不是针对 REFER。

## REFER 已带报告且用户配置允许：复制收到的位置正文

按 §6.4，收到的 REFER 被视为隐式请求向始发 MCPTT 客户端授予话权。其 `application/vnd.3gpp.mcptt-location-info+xml` 正文的 `<location-info>` 根元素内含 `<Report>`；按主叫 MCPTT ID 查到的用户配置档中，`<ruleset>` 下的 `<allow-location-info-when-talking>` 为 `true`（TS 24.484）。

两个内层条件都满足，PF 须把收到的这份位置正文从 REFER 复制到出站 INVITE。配置看主叫用户，不是看组文档。（§10.1.1.3.1.2；步骤 18a) 外层条件；第一个 if 的 a)、b) 及 then）

## 不能用入站报告时：已有终端位置且同一配置允许，才补入报告

仍在步骤 18a) 的隐式话权分支中，首个“来件含报告且配置为 true”的组合不成立。PF 手头已有始发客户端的位置，且主叫同一配置档的 `<allow-location-info-when-talking>` 为 `true`。

在这两个条件下，PF 须在出站 INVITE 中加入 `application/vnd.3gpp.mcptt-location-info+xml` 正文，`<location-info>` 根元素内含 `<Report>`。这不是让服务端在用户未允许时用自己的位置数据绕过限制，也未要求临时查询位置。（§10.1.1.3.1.2；步骤 18a) 内的 otherwise；第二个 if 的 a)、b) 及 then）

## 转发 INVITE 不以隐式话权请求为条件

PF 处理这次预安排组呼，已经走到步骤 19)。

须按 TS 24.229 转发 SIP INVITE。步骤 19) 不在步骤 18a) 的位置分支内。（§10.1.1.3.1.2；步骤 19)）

## 收到 INVITE 的临时响应：丢弃，不转发

PF 收到上述 SIP INVITE 的临时响应。

PF 须丢弃收到的临时响应，不向上游转发。不要与 PF 已向客户端发送的 REFER 最终响应混为一谈。（§10.1.1.3.1.2；SIP provisional responses 分支步骤 1)；对照 REFER 响应步骤 13)、14)）

## 收到 302：生成另一条 INVITE，并按预建立会话和来件内容构造 SDP

PF 收到上述 INVITE 的 SIP 302 (Moved Temporarily)。

PF 须按 §6.3.2.1.10 生成 SIP INVITE，在其中带上 SDP offer，再按 TS 24.229 转发。新 offer 的依据是预建立会话建立时协商的 SDP offer、此后的会话修改（如有），以及入站 REFER 内嵌的 SDP offer（如有）。最后这一项沿 Refer-To 的 `cid` URL 找到 `application/resource-lists+xml` 正文，再取 `<resource-lists>` → `<list>` → `<entry>` 内 SIP URI 的 headers 部分中 hname 为 `body` 的参数；不是去读 302 响应的正文。来件未带这个可选 offer，不免除新 INVITE 携带 SDP offer 的要求。（§10.1.1.3.1.2；SIP 302 分支步骤 1)–3)，尤其步骤 2) 的 SDP 依据及 if any）

## 适用边界

本款区分位置报告的来源和 INVITE 的两个应答分支。隐式申请话权不等于已获话权；302 的专门处理也不能套到所有 3xx。这里的 SDP 是 offer，不是对端已接受的媒体结果。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [回到主叫端，看 REFER 的资源清单和条目 URI 如何构成。](originate-prearranged-group-call-over-pre-established-session-at-client.md)
- [对照按需组呼：入站是 INVITE，其位置复制条件另有规定。](forward-alias-resource-priority-and-location-in-originating-group-invite.md)
- [回看如何构造发往控制侧的 INVITE](accept-pre-established-group-refer-and-build-controlling-side-invite.md)
- [对照临时响应、302 与 200 和错误的处理](handle-pre-established-group-invite-response-and-priority-info-at-participating-function.md)
