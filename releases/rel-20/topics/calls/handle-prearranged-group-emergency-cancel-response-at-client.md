# 预安排组呼撤销紧急状态：re-INVITE 成功或被拒后，组、组呼和告警各是什么状态？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.4。按需会话和预建立会话均适用。这里看 MCPTT 客户端在进行中的预安排组呼内发出撤销紧急状态的 re-INVITE 后如何处理应答，以及收到会话内 INFO 的条件。

## 2xx：组退出紧急状态，组呼回到可进入紧急状态

客户端收到该 SIP re-INVITE 的 2xx 应答。

客户端须按 TS 24.380 [5] 与用户面交互，把该组的 MEG 设为 MEG 1（no-emergency），把该组的 MEGC 设为 MEGC 1（emergency-gc-capable）。告警 MEA 是否清除，另看步骤 4)。（§10.1.1.2.1.4；收到 re-INVITE 的 2xx，应答步骤 1)–3)）

## 2xx：MEA 4、原请求没有发起者元素、应答没有告警码 149，三项都满足才按此步清除告警

当前为 MEA 4（Emergency-alert-cancel-pending）；已发 re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文不含 `<originated-by>`；针对优先组呼请求的 2xx 应答中，没有 §4.4 所述且警告文本的 `mcptt-warn-code` 为 `149` 的 `Warning` 头字段。

三项同时满足时，客户端须把 MEA 设为 MEA 1（no-alert）。这里排除的是带指定警告码的头字段，不要求应答完全没有 `Warning`。（§10.1.1.2.1.4；收到 re-INVITE 的 2xx，应答步骤 4)）

## 收到 INFO：用 Request-URI 中的会话 ID 判断

客户端收到 SIP INFO 请求，其 `Request-URI` 包含一个 MCPTT session ID，且该 ID 标识进行中的组会话。

客户端须执行 §6.2.8.1.13 的动作。这是收到另一个请求，不是收到 re-INVITE 应答。（§10.1.1.2.1.4；2xx 步骤 4) 后的独立段落：On receiving a SIP INFO request）

## 4xx、5xx、6xx：组仍处于紧急状态，会话保持紧急组呼级优先级

客户端收到该 re-INVITE 的 SIP 4xx、5xx 或 6xx 应答。

客户端须把该组的 MEG 设为 MEG 2（in-progress）。注 3 说明：撤销请求被拒，会话状态不变，仍按 MCPTT 紧急组呼级优先级继续。本段没有另行指定 MEGC 应设成哪个值。（§10.1.1.2.1.4；收到 re-INVITE 的 4xx、5xx 或 6xx，应答步骤 1)；NOTE 3）

## 拒绝应答的步骤 2)：应答表明有告警，已发请求没有发起者元素

4xx、5xx 或 6xx 应答的 `application/vnd.3gpp.mcptt-info+xml` 正文含值为 `true` 的 `<alert-ind>`，且已发 re-INVITE 的同一 MIME 类型正文不含 `<originated-by>`。

客户端须把 MEA 设为 MEA 3（emergency-alert-initiated）。这一步要对照两条消息：告警指示取自应答，发起者元素查原请求。（§10.1.1.2.1.4；收到 re-INVITE 的 4xx、5xx 或 6xx，应答步骤 2)）

## 拒绝应答的步骤 3)：两个缺项都查应答，恢复进入流程前的告警状态

4xx、5xx 或 6xx 应答既没有带 `<alert-ind>` 的 `application/vnd.3gpp.mcptt-info+xml` 正文，也没有 `<originated-by>` 元素。

MEA 须恢复为进入本次撤销流程前的值，不是固定恢复成 MEA 3。应答的该类型正文里有值为 `false` 的 `<alert-ind>`，与没有这个元素不同。（§10.1.1.2.1.4；收到 re-INVITE 的 4xx、5xx 或 6xx，应答步骤 3)）

## 适用边界

MEG 是组的紧急状态，MEGC 是组呼的紧急状态，MEA 是紧急告警状态。组呼中撤销紧急状态不是释放会话。以下应答规则针对 re-INVITE，不是无进行中组呼时另发的 MESSAGE。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照初始 INVITE 的应答处理，不要套到撤销用的 re-INVITE 上。](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)
- [从业务架构看在网组紧急告警取消，区分各方的状态。](on-network-group-emergency-alert-cancellation.md)
- [查紧急状态撤销请求如何构造](request-cancel-in-progress-emergency-on-prearranged-mcptt-group.md)
- [对照撤销紧迫险情怎样处理应答](cancel-in-progress-imminent-peril-at-prearranged-group-client.md)
- [区分收到撤销响应与收到携带撤销标志的请求](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)
