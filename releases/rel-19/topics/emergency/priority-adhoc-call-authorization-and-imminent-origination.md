# 优先 ad hoc 组呼授权与 imminent peril 发起

TS 24.379 V19.4.0 §§6.2.8.1.24–.25，印刷页 86–87，Stage 3；限 MCPTT 客户端从用户收到紧急或 imminent peril ad hoc 组呼的发起请求。

## 紧急组呼查紧急发起权限

用户请求发起紧急 ad hoc 组呼。 客户端须用主叫的 MCPTT ID 定位其 MCPTT 用户档，检查 ruleset 中的 allow-emergency-adhoc-group-call。该值为 true 才判已授权，其余情形均判未授权。（§6.2.8.1.24；紧急 ad hoc 组呼段）

## Imminent peril 组呼查自己的发起权限

用户请求发起 imminent peril ad hoc 组呼。 客户端须用主叫的 MCPTT ID 定位其 MCPTT 用户档，检查 ruleset 中的 allow-imminent-peril-adhoc-group-call。该值为 true 才判已授权，其余情形均判未授权。（§6.2.8.1.24；imminent peril ad hoc 组呼段）

## 获授权且两个状态同时满足时，写指示和优先级

用户的 imminent peril ad hoc 组呼发起请求已按 §6.2.8.1.24 判为已授权；呼叫状态为 MIAGC 1，且紧急 ad hoc 组状态为 MEAG 1。 客户端须在 SIP 请求的附录 F.1 application/vnd.3gpp.mcptt-info+xml 正文设 imminentperil-ind=true，将呼叫状态设为 MIAGC 2，将 imminent peril ad hoc 组状态设为 MIAG 4，并加入 §6.2.8.1.15 规定取值的 Resource-Priority。（§6.2.8.1.25；触发段及步骤 1(a)–(d)）

## 适用边界

用户档字段层级按 §6.2.8.1.24 的措辞记录，未核 TS 24.484 的完整 XML 路径或规则冲突处理。未满足状态条件时，§6.2.8.1.25 未指定拒绝响应或改走其他流程。不把发起授权等同于建呼成功。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=87)。

## 相关主题

- [紧急发起与两类请求的 2xx 处理](priority-adhoc-group-call-origin-and-2xx.md)
- [Resource-Priority 值的配置来源](resource-priority-config-values.md)
