# 按需聊天组呼的初始 INVITE 发给谁？何时须带 Resource-Priority？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.1。MCPTT 用户请求发起或加入按需聊天组呼，客户端已通过组文档检查，正在构造初始 SIP INVITE。

## SIP Request-URI 和 XML 中的 mcptt-request-uri 各指向谁？

- **SIP Request-URI：**须填服务该用户的**参与 MCPTT 功能的公共服务标识（PSI）**。注 1 说明客户端配置有该 PSI。（第 9 项、注 1）
- **XML `<mcptt-request-uri>`：**这个近似同名的元素在 `application/vnd.3gpp.mcptt-info+xml` 正文中，须填**被叫组的标识**。（第 13 项 b）
- **P-Preferred-Identity：**可以带；若带，填写 TS 24.229 所述的**公共用户标识**。它不决定请求发往哪个参与功能。（第 10 项）

## 带不带 Resource-Priority，看哪种状态？

读的是**客户端为本组记录的状态**，不要把两套状态机的编号混用。

| 哪套状态机 | 命中任一状态时 | 客户端须做什么 |
| --- | --- | --- |
| 紧急组状态（MEG） | `MEG 2: in-progress` 或 `MEG 4: confirm-pending` | 按 §6.2.8.1.2 处理。第 11 项本身没有直接列出头字段。 |
| 紧迫险情组状态（MIG） | `MIG 2: in-progress` 或 `MIG 4: confirm-pending` | 加入 `Resource-Priority`，并按 §6.2.8.1.12 处理。（第 12 项） |

第 12 项没有说其他状态一律禁止带 `Resource-Priority`。若要判断 MEG 分支的具体动作，应看第 11 项引用的流程。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.1 初始 INVITE 第 9–12 项、注 1 及对照项 13 b。

相关：[同一请求如何声明业务、设置会话定时器](chat-on-demand-invite-service-and-timer-headers.md)；[对照：按需预安排组呼的初始 INVITE](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)。
