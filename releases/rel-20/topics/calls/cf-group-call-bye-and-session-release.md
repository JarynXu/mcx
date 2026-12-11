# 预安排组呼拆话：控制功能收到 BYE 和主动释放整场会话，各执行哪条流程？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.3、§10.1.1.4.4.1–2。处理方是控制 MCPTT 功能（CF）。两条入口分别看收到的请求和会话是否需要释放。

## 收到 SIP BYE：走接收侧流程

终止侧的 CF 收到 SIP BYE 请求。CF 须按 §6.3.3.2.4 处理该请求。（§10.1.1.4.3，第一段，接收 SIP BYE）

## 主动释放整场组呼会话：走会话释放流程

按 §6.3.8.1，组呼的 MCPTT 会话需要释放。此时 CF 须执行 §6.3.3.1.5；这里要释放的是整个组呼会话。（§10.1.1.4.4.1，CF 发起拆话的范围；§10.1.1.4.4.2，第一段，整场组呼会话释放）

## 适用边界

收到一条 BYE 不能单独证明已满足 §6.3.8.1 的释放条件。这里的接收侧条款没有指定该 BYE 由哪个节点发出。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [只需移出一个客户端时，查看客户端定向的 BYE](cf-group-call-remove-one-client.md)
- [查看拆话时撤销发起者隐式归属的两个条件](cf-group-call-end-cancel-initiator-affiliation.md)
- [区分被叫侧参与功能收到控制功能所发 BYE 的情况](handle-group-bye-at-terminating-participating-function.md)
