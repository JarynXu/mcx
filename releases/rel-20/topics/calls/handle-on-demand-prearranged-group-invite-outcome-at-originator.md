# 预安排组呼：始发客户端收到 2xx 怎么办？哪一种 403 才进入归属后重发的流程？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.1。这里是发出初始 INVITE 的 MCPTT 客户端，不是受邀客户端。末段还规定了收到与进行中组会话对应的 INFO 时的处理。

## 2xx：与用户面交互；特定组呼状态还要做专门处理

始发客户端收到该 INVITE 的 SIP 2xx 应答。

客户端须按 TS 24.380 [5] 与用户面交互。若紧急组呼处于 MEGC 2（emergency-call-requested）或 MEGC 3（emergency-call-granted），或者紧迫险情组呼处于 MIGC 2（imminent-peril-call-requested）或 MIGC 3（imminent-peril-call-granted），还须执行 §6.2.8.1.4。这四项说的是组呼状态，不是收到任意 2xx 都执行该条。（§10.1.1.2.1.1；收到 INVITE 的 SIP 2xx 应答，步骤 1)、2)）

## 2xx 不等于必须向用户显示「已确认」，也不强制订阅会议事件

客户端在处理上述 2xx 应答。

如果从 `P-Answer-State` 头字段收到了应答状态，可把收到的状态告诉用户；原文列的是 `Unconfirmed` 或 `Confirmed`。客户端也可按 §10.1.3.1 订阅会议事件包。两项都是 may，不是必做步骤。（§10.1.1.2.1.1；收到 SIP 2xx 应答，步骤 2A)、3)）

## 403：同时核对 Warning 文本和原请求的远端触发标记

收到 SIP 403 Forbidden，应答的 `Warning` 头字段文本为 `120 user is not affiliated to this group`（§4.4），而且已发送的 INVITE 中 `<remotely-initiated-call-request-ind>` 为 `true`。

此时客户端须按 §9.2.1.2 为该用户办理目标 MCPTT 组的归属；如果归属流程未成功，须跳过本条剩余步骤。只有相同的 403 或只有远端触发标记，都不足以触发这里的处理。（§10.1.1.2.1.1；收到带 Warning 120 的 403 的引导条件；步骤 1)、2)A)）

## 处理归属 NOTIFY；若仍未归属目标组，就不再发起

上述 403 分支未在归属流程失败处停止；步骤 3) 描述收到 SIP NOTIFY 的情形（TS 24.229 [4]、RFC 3856 [51]、RFC 6665 [26]）。

如果 NOTIFY 有按 §9.3.1 构造的 `application/pidf+xml` 正文，且其中是逐用户的归属信息，须判断该信息是否表明用户已归属。如果收到的逐用户信息表明用户未归属目标组，须跳过余下步骤。走到步骤 4) 时，须按本条重新发起会话建立。这里没有规定等待超时，也没有给缺少这类正文的通知指定一个默认的归属结果。（§10.1.1.2.1.1；Warning 120 分支：步骤 3)、3)A)–B)、4)）

## 4xx、5xx、6xx 的组呼状态处理另有一条

始发客户端收到该 INVITE 的 SIP 4xx、5xx 或 6xx 应答。

若紧急组呼处于 MEGC 2 或 MEGC 3，或紧迫险情组呼处于 MIGC 2 或 MIGC 3，客户端须执行 §6.2.8.1.5。它与 2xx 时引用的 §6.2.8.1.4 不同；这一段没有把任意失败应答都变成“先归属再重发”。（§10.1.1.2.1.1；收到 SIP 4xx、5xx 或 6xx 应答的段落：条件 1)、2) 与结句）

## INFO 是新请求，用 Request-URI 中的会话 ID 判断适用范围

客户端收到 SIP INFO 请求。

如果 Request-URI 含有标识一条进行中组会话的 MCPTT session ID，客户端须执行 §6.2.8.1.13。触发这段的是 INFO 请求，而不是 INVITE 的应答；这里识别的是会话 ID，不是目标组 ID。（§10.1.1.2.1.1；末段：On receiving a SIP INFO request）

## 适用边界

这是对指定消息和状态的处置，不是所有 403 的重试策略。发起归属与重新建立会话是两步；流程要求重新发起时，不等于重发已经成功。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看客户端如何向目标组发起归属。](../groups/mcptt-client-publish-group-affiliation-change.md)
- [对照逐用户归属 PIDF 的字段，别把它读成逐组报告。](../groups/read-per-user-and-per-group-mcptt-affiliation-pidf.md)
- [区分业务上的远端触发与客户端发出的 INVITE。](remotely-initiated-mcptt-call.md)
- [对照最初 INVITE 正文包含哪些信息](compose-on-demand-prearranged-group-invite-body-at-client.md)
