# 收到优先临时组呼释放请求时怎样复位

TS 24.379 V19.4.0 §6.2.8.1.27，Stage 3；限在正在进行或建立的 MCPTT 组会话中收到紧急或迫在眉睫危险临时组呼释放请求。

## 呼叫仍在请求状态：呼叫必复位，组状态有条件复位

紧急呼叫处于 MEAGC 2（emergency-call-requested），或迫在眉睫危险呼叫处于 MIAGC 2（imminent-peril-call-requested）。 各分支须将相应呼叫状态置为 MEAGC 1（emergency-gc-capable）或 MIAGC 1（imminent-peril-gc-capable）。只有相应组状态命中原文所写的 MEAG 3 或 MIAG 3（confirm-pending），才将其置为 MEAG 1（no-emergency）或 MIAG 1（no-imminent-peril）。（§6.2.8.1.27；1(a)–(b)、2(a)–(b)）

## 条目按已授予状态分流：相应的组和呼叫都要复位

原文步骤 3 写作 MEAGC 2: emergency-call-granted，步骤 4 写作 MIAGC 2: imminent peril-call-granted。 步骤 3 须将紧急组状态置为 MEAG 1（no-emergency）、呼叫状态置为 MEAGC 1（emergency-gc-capable）。步骤 4 须将迫在眉睫危险的组状态置为 MIAG 1（no-imminent-peril）、呼叫状态置为 MIAGC 1；步骤 4 的目标标签写作 imminent-peril-capable，未带步骤 2 里的 gc。（§6.2.8.1.27；3(a)–(b)、4(a)–(b)）

## 释放条款的编号和相邻流程不一致

对照同版的发起、2xx 响应和预建立会话的发起结果条款。 §6.2.8.1.21 和 §6.2.8.1.25 把相应组的 confirm-pending 写成 MEAG 4 与 MIAG 4；§6.2.8.1.22 和 §6.2.8.1.26 把相应呼叫的 granted 写成 MEAGC 3 与 MIAGC 3。不能用相邻流程的编号替换释放条款的编号并称其已获核实。（§6.2.8.1.27；1–4 与相邻过程的状态标签对照）

## 预建立会话是注中给出的适用例

呼叫通过 TS 24.380 §9.2.2 的流程在预建立会话中释放。 §6.2.8.1.27 注说明上述条件可用于这种释放，不把预建立会话设为本条的必要条件。本页只记录交叉引用，不展开 TS 24.380 的释放流程。（§6.2.8.1.27；注）

## 适用边界

原文列的是优先临时组呼的组状态和呼叫状态，不据此推断释放整个组会话、清除用户级紧急状态或指定 SIP 方法。表述冲突保留，不替实现选择匹配码。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=88)。

## 相关主题

- [发起紧急临时组呼与处理 2xx](priority-adhoc-group-call-origin-and-2xx.md)
- [危险临时组呼的授权和发起](priority-adhoc-call-authorization-and-imminent-origination.md)
- [预建立会话收到 re-INVITE 的发起结果](preestablished-priority-adhoc-call-origination-result.md)
- [4xx、5xx 或 6xx 是另一种复位触发](priority-adhoc-group-call-negative-response.md)
