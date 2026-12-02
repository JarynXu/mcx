# 预建立 ad hoc 组呼：re-INVITE 怎样报告发起结果

TS 24.379 V19.4.0 §6.2.8.1.26，印刷页 87，Stage 3。客户端已发 SIP REFER 请求紧急或 imminent peril ad hoc 组呼，并在该 REFER 指向的预建立会话中收到 SIP re-INVITE。

## 紧急请求：缺少紧急指示或指示为 true，还须没有 imminent peril 指示

MEAGC 为 2，且 re-INVITE 的 application/vnd.3gpp.mcptt-info+xml 正文中 adhoc-emergency-ind 缺少或为 true，并且没有 imminentperil-ind。 客户端须把该组的 MEAG 设为 2（若已为 2 则不必重设），并将紧急 ad hoc 呼叫状态设为 MEAGC 3。imminentperil-ind=false 仍是元素存在，不满足本条件。（§6.2.8.1.26；步骤 1(a)(i)–(ii)）

## Imminent peril 请求：指示缺少或为 true

MIAGC 为 2，且 re-INVITE 的 imminentperil-ind 缺少或为 true。 客户端须将 imminent peril ad hoc 呼叫状态设为 MIAGC 3，将 imminent peril ad hoc 组状态设为 MIAG 2。步骤 2(a) 没有再设 adhoc-emergency-ind 条件。（§6.2.8.1.26；步骤 2(a)(i)–(ii)）

## Imminent peril 指示为 false 且紧急指示为 true，只改紧急组状态

MIAGC 为 2，re-INVITE 的 imminentperil-ind=false 且 adhoc-emergency-ind=true。 客户端须将该 ad hoc 组的 MEAG 设为 2；本分支没有写 MIAGC、MIAG 或 MEAGC 的额外变更。注解释该场景：组已处于紧急状态，imminent peril 请求被拒，客户端按该组的紧急级别参加。（§6.2.8.1.26；步骤 2(b) 及注）

## 适用边界

这里只解释该 re-INVITE 的三条分支。缺少指示时的处理不通用于其他请求和响应；原文未说明其余元素组合的行为，也不以状态更新证明媒体可用。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=88)。

## 相关主题

- [查另一条 SIP 2xx 状态处理](priority-adhoc-group-call-origin-and-2xx.md)
- [查发起权限与初始请求](priority-adhoc-call-authorization-and-imminent-origination.md)
