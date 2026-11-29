# 在网 ad hoc 组通信：谁须在媒体继续传输前确认建呼请求？

**发起者可指定哪些 MCX 用户必须先确认收到建呼请求，媒体才能继续传输。**TS 22.280 V20.2.0 §6.15.5.2 R-6.15.5.2-006（印刷页 51）要求 MCX 服务提供这种指定机制。不能一律要求所有参与者确认；条文也没有要求每次组通信都使用这项机制。

这里是**所指定用户、建呼请求、媒体之前**的要求。它不规定固定人数、如何汇集多个确认、多久超时，或未回复或拒绝后继续还是结束。即使满足确认条件，也不能据此保证媒体传输或证明实际送达，不能把这种确认当作 SIP ACK。

## 与普通组通信的通知、确认分开查

[ad hoc 组通信的通知和确认](ad-hoc-group-communication-notification.md)在同版 §6.15.5.4，R-001 引用 §6.2.1。查 A.1 时，通用 §6.2.1 的条目印为 `NA`（印刷页 72），而本页的 **R-6.15.5.2-006 明列**（页 76）。不能把通用节的 `NA` 套给本条，也不由此裁决这两段如何组合。

第 6 章限定在网（印刷页 31）。本版规范性表 A.1（MCPTT，页 76）、B.1（MCVideo，页 87）和 C.1（MCData，页 98）均列本条。若查 [TS 22.179 V20.0.0 的 MCPTT 在网组呼确认与到期](group-call-setup-acknowledgement.md)，按该规范自己的条件读，不把它的人数、超时或到期动作移入本条。

已到终止阶段时，另查[组通信处理、终止及临时组不再保留](ad-hoc-group-communication-processing-and-termination.md)，不以本页的确认作为拆话条件。

依据：[3GPP TS 22.280 V20.2.0（Release 20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) · [来源记录](../../sources.json) · [结构化记录](ad-hoc-group-communication-selected-setup-acknowledgement.json)
