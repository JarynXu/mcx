# 预建立环境监听的 REFER 怎样检查主叫、被叫和授权

TS 24.379 V19.4.0 §11.1.6.3.1.4，Stage 3；限始发参与 MCPTT 功能收到预建立会话的环境监听 SIP REFER 时，本节入口与步骤 2–7。

## 被叫身份通过 Refer-To 的 cid 指向独立资源清单

按本节入口识别预建立环境监听 REFER。 Refer-To 的 cid 指向 application/resource-lists+xml 正文，并匹配 Content-ID。资源清单有一项，其 uri 属性中的 SIP URI 承载被叫 MCPTT ID。该 SIP URI 的 body 参数中，原文所写 application/vnd.3gpp.mcptt-info MIME 正文的 session-type 为 ambient-listening。（§11.1.6.3.1.4；入口 1–3）

## 主叫公共用户身份没有有效业务绑定时返回 404/141

始发参与功能处理 REFER 的主叫身份。 参与功能从 P-Asserted-Identity 的公共用户身份（PUI）确定主叫 MCPTT ID；找不到绑定或既有绑定过期时须返回 404，Warning 141，停止后续步骤。（§11.1.6.3.1.4；步骤 2–3）

## 资源清单不可确定被叫时，列明的三种情形返回 403/145

参与功能检查 Refer-To 的 cid、所指向的资源清单和条目正文。 未带 Refer-To 的 cid 所引用的 application/resource-lists+xml 正文；或全部列表合计多于一项且每项都含带 session-type 的 application/vnd.3gpp.mcptt-info MIME 正文；或合计只有一项且其同类正文中的 session-type 不是 ambient-listening。任一条命中时，须返回 403，Warning 145，停止后续步骤。（§11.1.6.3.1.4；步骤 4–6）

## 远端发起与本地发起各查自己的许可，缺失或 false 返回 403/154

所收 REFER 的 application/vnd.3gpp.mcptt-info+xml MIME 正文中，ambient-listening-type 为 remote-init 或 local-init。 remote-init 查 MCPTT 用户档 ruleset 的 allow-request-remote-initiated-ambient-listening；local-init 查 allow-request-locally-initiated-ambient-listening。相应元素不存在或为 false 时，须返回 403，Warning 154，停止后续步骤。（§11.1.6.3.1.4；步骤 7(a)–(b)）

## 适用边界

本页不判定步骤 1 对资源不足或拥塞的处理（其中原文使用 INVITE），也不覆盖步骤 8 起的路由、媒体或发起结果。规范在步骤 5–6 和步骤 7 所用媒体类型写法不同，本页保留差异；不推导未列的条目数、类型或布尔值分支。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=483)。

## 相关主题

- [对照直接用 INVITE 发起的按需环境监听](ambient-listening-ondemand.md)
