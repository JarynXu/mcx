# 新建重组组呼时，控制功能向哪些组成组发 INVITE，又把 200 OK 回给谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2 步骤 14)f)。预安排 MCPTT 组呼尚未进行，控制 MCPTT 功能（CF）处理入站 SIP INVITE；请求中的目标组标识是临时组标识（TGI）或基于预配置组的组重组标识。

## 逐个邀请其他组成组，跳过主叫组

主叫组成组由入站 INVITE 的 `<mcptt-calling-group-id>` 标明。

CF 须对其余每个组成组分别按 §10.1.1.4.1.2 生成 SIP INVITE，发往拥有该组成组标识的 MCPTT 服务器。注 6 说明，接收这个 INVITE 的服务器在此充当非控制 MCPTT 功能。这里按组成组发邀请，不是按成员逐个发。（§10.1.1.4.2；步骤 14)f)i)、注 6）

## 200 OK 回给发起邀请的非控制功能

要回答的是收到的 INVITE，而不是 CF 发给其他组成组的新 INVITE。

CF 须按 §6.3.3.2.3.2 生成 SIP 200 (OK)，按 §6.3.3.2.1 在其中放入对入站 INVITE 的 SDP offer 的 SDP answer，再按 TS 24.229 朝发起邀请的非控制 MCPTT 功能发送该响应。（§10.1.1.4.2；步骤 14)f)ii)–iv)）

## 适用边界

本段没有把其他组成组已经应答列为返回这个 200 OK 的条件。不能用它证明所有组成组都已接听。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [检查来件是否带有主叫组成组标识；缺失时怎样拒绝](cf-incoming-group-regroup-data-and-constituent-id.md)
- [对照另一组标识条件：何时向发起会话的客户端回 480](cf-new-call-regroup-member-admission-and-tng1.md)
