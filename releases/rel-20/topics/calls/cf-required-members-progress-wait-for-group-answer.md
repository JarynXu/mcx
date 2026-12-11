# 客户端 INVITE 都已回 200，为什么控制功能还要等伙伴组的 200？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）处理预安排组呼。它按 §10.1.1.4.1.1 向客户端发出 INVITE，也按 §10.1.1.4.1.2 发出邀请伙伴组的 INVITE。

## 伙伴组的 183 指示有必需成员时，客户端的应答不能替代伙伴组的应答

CF 收到对 §10.1.1.4.1.2 那条 INVITE 的 SIP 183 (Session Progress)，其中指示有必需组成员；确认建呼定时器 TNG1 正在运行，且按 §10.1.1.4.1.1 发给各 MCPTT 客户端的全部 INVITE 都已收到对应的 SIP 200 (OK)。CF 仍须等到 §10.1.1.4.1.2 那条 INVITE 的 200 (OK) 到达，才能为送到本组控制功能的入站 INVITE 生成 200 (OK)。前一个 200 是 CF 等待的响应，后一个是 CF 生成的响应。（§10.1.1.4.2；步骤 15 之后的第二个 183 分支（必需组成员指示、TNG1 正在运行））

## 适用边界

这个分支没有给出等待时长，也没有说只要客户端的 200 全到就可以先向邀请方应答。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查伙伴组 INVITE 的目标及发送方向](invite-partner-hosted-mcptt-group-at-controlling-function.md)
- [对照 TNG1 未运行、支持媒体缓冲时如何处理 183 Unconfirmed](cf-unconfirmed-progress-buffered-answer.md)
