# 收到远程组呼请求后，谁呼叫目标组？本机用户会收到提示吗？

请求的是一个用户，实际发起组呼的是另一个用户的客户端。目标端收到要求发起组呼的 SIP MESSAGE 后，由**收到请求的 MCPTT 客户端**呼叫请求中指定的组。这不是[切换本机的选定组](remote-selected-group-target-affiliation-and-change.md)。[请求方的权限和角色](remote-group-call-request-permission-and-roles.md)见另一页。

**怎么发起呼叫，看目标端的本地策略：**

| 本地策略和会话状态 | 目标客户端的动作 |
|---|---|
| 策略指定按需会话 | 须调用 §10.1.1.2.1.1 的[按需组呼流程](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)，向目标组发起呼叫；初始请求是 SIP INVITE。 |
| 策略指定预建立会话，且有可用会话 | 须调用 §10.1.1.2.2.1 的[预建立会话组呼流程](originate-prearranged-group-call-over-pre-established-session-at-client.md)，向目标组发起呼叫；初始请求是 SIP REFER。 |
| 策略指定预建立会话，但没有可用会话 | 本版编辑注将客户端如何处理列为待研究（FFS）。本条没有指定退回 INVITE，也没有规定直接报组呼失败。 |

**是否提示用户，看来件 MCPTT 信息体中的 `<notify-remote-user>`。** 为 `true` 时，客户端**可以**告诉本机用户收到了呼叫指定组的请求，不是必须提示。为 `false` 时，上述两种发起流程都规定**不得**提示已收到请求，也**不得**提示组呼正在发起。这说的是接收请求和发起过程，不是一次通话从头到尾的界面规范。

若来件 `application/vnd.3gpp.mcptt-info+xml` 的 `mcpttinfo/mcptt-Params/anyExt` 下，`<ric-app-level-priority>` 给出了命名空间和优先级值，客户端**可以**把收到的值写入初始请求的 `Resource-Priority` 头字段：按需路径写在 INVITE，预建立路径写在 REFER。发起流程结束后，再看[如何报告组呼结果](remote-group-call-target-outcome-message.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.2.2 收到请求后的步骤 1–3 及步骤 3 后的编辑注。
