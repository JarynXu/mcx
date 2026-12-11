# 主叫侧参与功能收到聊天组的按需 INVITE，哪些情况回 500、404、403 或 488？

3GPP TS 24.379 V20.1.0（Rel‑20，Stage 3）§10.1.2.3.1.1。来件的组标识须指向聊天组，`application/vnd.3gpp.mcptt-info+xml` 正文中的 `<session-type>` 为 `chat`。本条所说的组标识取自该正文的 `<mcptt-request-uri>`，不是 SIP 请求行。紧急指示和紧迫险情指示分别取自该类型正文的 `<emergency-ind>`、`<imminentperil-ind>`。

| 主叫侧参与功能发现什么 | 怎样处理 |
|---|---|
| 资源不足以处理请求，或有拥塞风险 | 可以回 **500**，也可以在该响应中按 RFC 3261 带 `Retry-After`；不在这一步拒绝就继续。若任一优先指示为 `true`，且按 §6.3.2.1.8.1 确认为获准发起的优先呼叫，本地策略可以选择接受（步骤 1、注 1）。 |
| 从主叫公共用户身份查不到 MCPTT ID 绑定，或已有绑定过期 | 须回 **404**，`Warning` 文本为 `141 user unknown to the participating function`，停止余下步骤。主叫公共用户身份取自来件的 `P-Asserted-Identity`；注 2 说明，公共用户身份与 MCPTT ID 在服务授权时绑定（步骤 2、2a，注 2 引用 §7.3）。 |
| 已识别该用户，但本地策略不准其发起聊天组呼 | 须回 **403**，`Warning` 文本为 `108 user not authorised to make chat group calls`（步骤 3）。两处 `Warning` 都按 §4.4 填写。 |
| SDP offer 中的媒体参数不可接受，或未提供 MCPTT 话音编解码器 | 须回 **488**。步骤 4 同时检查这两个条件；都通过才继续。 |

这些是主叫侧参与功能的入口检查。注 1 允许本地策略在资源或拥塞检查时接受获授权的优先呼叫，不等于可跳过主叫身份、发起权限或媒体检查。

[同时组呼数和组归属另有两种 486](chat-pf-orig-invite-call-and-affiliation-limits.md)；[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.3.1.1 定义 1–3、接收条件、步骤 1–4 及注 1、2。
