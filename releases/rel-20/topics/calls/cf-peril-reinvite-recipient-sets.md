# 紧迫险情 re-INVITE 到达主控后，主控分别向谁发 re-INVITE 和 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.8 步骤 1)。控制 MCPTT 功能（CF）处理发起紧迫险情的 SIP re-INVITE。来件的紧迫险情指示为 `true`，组的进行中紧急状态为 `false`，调用流程已做发起权限检查。以下比较的是组的进行中**紧迫险情**状态。

## 险情已在进行：将这名用户的新指示通知其他已附属成员

若组的进行中紧迫险情状态为 `true`，且该 MCPTT 用户给出一个新的紧迫险情指示，CF 须按 §6.3.3.1.11 为组内其他每一名已附属成员生成 SIP MESSAGE，将 `application/vnd.3gpp.mcptt-info+xml` 正文中的 `<imminentperil-ind>` 设为 `true`，再按 TS 24.229 发送。此处没有把收件人限于未参呼成员。（§10.1.1.4.8，步骤 1)a)i)A)–B)）

## 组刚进入险情：向其他通话参与者发 re-INVITE

若组的进行中紧迫险情状态为 `false`，CF 须先把组的该状态改为 `true`，按 §6.3.3.1.15 为本次紧迫险情组呼生成 SIP re-INVITE，并发给组呼中的所有其他参与者。（§10.1.1.4.8，步骤 1)b)i)–iii)）

## 同次升级中，向未参呼的已附属成员发 MESSAGE

组的进行中紧迫险情状态原为 `false`，CF 按步骤 1)b) 升级组呼时，CF 须按 §6.3.3.1.11 为每一名已附属但没有参加这次组呼的成员生成 SIP MESSAGE，通知这名用户的紧迫险情指示。将 `application/vnd.3gpp.mcptt-info+xml` 正文中的 `<imminentperil-ind>` 设为 `true`，按 TS 24.229 发送。（§10.1.1.4.8，步骤 1)b)iv)A)–B)）

## 适用边界

条款规定了 CF 应把请求发给谁，没有说明每个终端都已收到、接受或显示通知。不能把 1)b) 的“未参呼”条件加到 1)a)，也不能把 1)a) 的收件人名单用于 1)b) 的 MESSAGE。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [发起权限在哪里判断，CF 要记下什么？](cf-peril-reinvite-initiation-and-cache.md)
- [对照：如果来件是加入已在进行的组呼的 INVITE，而非 re-INVITE](cf-ongoing-call-imminent-peril-signalling.md)
