# 优先临时组呼收到 SIP 失败响应后怎样复位

TS 24.379 V19.4.0 §6.2.8.1.23，Stage 3；MCPTT 客户端收到优先临时组呼 SIP 请求的 4xx、5xx 或 6xx 响应。范围只含紧急与迫在眉睫危险临时组呼。

## 紧急呼叫：先复位呼叫，再检查组状态

紧急临时组呼状态为 MEAGC 2（emergency-call-requested）。 客户端须将呼叫状态置为 MEAGC 1（emergency-gc-capable）。组状态若为 MEAG 4（confirm-pending），还须置为 MEAG 1（no-emergency）。（§6.2.8.1.23；1(a)–(b)）

## 迫在眉睫危险呼叫：先检查组状态，再复位呼叫

迫在眉睫危险临时组呼状态为 MIAGC 2（imminent-peril-call-requested）。 步骤 2(a) 的原文条件写作 MIAG 1: confirm-pending；命中时组状态置为 MIAG 1: no-imminent-peril。无论该组状态条件是否命中，步骤 2(b) 都要求把呼叫状态置为 MIAGC 1（imminent-peril-gc-capable）。同版 §6.2.8.1.25 的发起步骤用 MIAG 4 表示 confirm-pending；两处编号不一致，不能把 MIAG 4 当成本处已确认的匹配条件。（§6.2.8.1.23 2(a)–(b)，印刷第 86 页；[§6.2.8.1.25 1(c)](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=88)，印刷第 87 页）

## 适用边界

条款以 or 连接两种分支，未规定两种呼叫状态同时命中时的优先级。条款中的 MIAG 编号冲突不据此更正；不将规则推广到 3xx、超时、重试、媒体或组呼释放。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=87)。

## 相关主题

- [紧急临时组呼的发起与 2xx 响应](priority-adhoc-group-call-origin-and-2xx.md)
- [优先临时组呼的授权和迫在眉睫危险呼叫发起](priority-adhoc-call-authorization-and-imminent-origination.md)
