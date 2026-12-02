# 优先 ad hoc 组呼：紧急发起与 2xx 状态处理

TS 24.379 V19.4.0 §§6.2.8.1.21–.22，印刷页 85–86，Stage 3；限 MCPTT 客户端处理紧急或 imminent peril ad hoc 组呼。

## 发起紧急 ad hoc 组呼时写入 SIP 指示和优先级

§6.2.8.1.24 已判定用户有权在目标 ad hoc 组发起该紧急组呼。 若 MCPTT 紧急状态尚未设置，须设置。须在 SIP INVITE 或 REFER 的 application/vnd.3gpp.mcptt-info+xml 正文设置 adhoc-emergency-ind=true，加入按 §6.2.8.1.15 取得的紧急 ad hoc 组呼 Resource-Priority，将 MEAGC 设为 MEAGC 2，将该组 MEAG 设为 MEAG 4。（§6.2.8.1.21，步骤 1–5）

## 2xx：紧急请求获准并清回 imminent peril 状态

优先 ad hoc 组呼的 SIP 请求收到 2xx，紧急 ad hoc 组呼状态为 MEAGC 2。 该 ad hoc 组尚非 MEAG 2 时须设为 MEAG 2；须将呼叫状态设为 MEAGC 3，同时将 imminent peril ad hoc 组呼状态和组级状态分别设为 MIAGC 1 和 MIAG 1。（§6.2.8.1.22，分支 1(a)–(c)）

## 2xx：imminent peril 请求获准

优先 ad hoc 组呼的 SIP 请求收到 2xx，imminent peril ad hoc 组呼状态为 MIAGC 2。 将呼叫状态设为 MIAGC 3，将 imminent peril ad hoc 组状态设为 MIAG 2。本分支不规定同时清除紧急 ad hoc 组及呼叫状态。原文用 or 连接两个分支，未说明两个条件同时出现时如何选择。（§6.2.8.1.22，分支 1 末尾及分支 2(a)–(b)）

## 适用边界

本页不重述 §6.2.8.1.24 授权规则、§6.2.8.1.25 的 imminent peril 发起，或失败响应与预建立会话后续处理。2xx 下的本条状态更新不单独证明端到端媒体已建立，不把 ad hoc 组呼指示当作独立告警。

[核对规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=86)。

## 相关主题

- [优先级配置值从哪里取](resource-priority-config-values.md)
- [独立的 ad hoc 组告警发起](adhoc-group-alert-origination.md)
