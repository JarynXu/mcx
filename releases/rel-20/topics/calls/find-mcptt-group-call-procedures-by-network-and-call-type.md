# 先选在网或离网：预安排组呼、受限聊天组呼、离网广播各查哪一节？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.0 是第 10 章的入口。先判断这通组呼是在网（on-network）还是离网（off-network），再按呼叫类型查条款。

## 在网：先分预安排组和受限聊天组，紧急组呼随相应类型查

要查在网 MCPTT 组呼中某个功能实体的步骤。

预安排组呼（prearranged group call）查 §10.1.1；受限聊天组呼（chat group (restricted) call）查 §10.1.2。两处都覆盖各功能实体的紧急组呼流程。因此，仅知道“这是在网紧急组呼”还不够，仍要知道是哪一种组呼。（§10.0；General 第 1–2 段：在网范围、两种组呼及其紧急呼叫流程）

## 离网：组呼和广播组呼分开查

要查离网 MCPTT 组呼流程。

离网组呼查 §10.2；如果查的是离网广播组呼，则看 §10.3。这个索引不能倒过来理解为“广播组呼只能在离网时使用”。（§10.0；General 第 1、3 段：off-network group call 和 off-network broadcast group call 的条款入口）

## 适用边界

本节给出查阅路径，不给 SIP 消息字段、建立呼叫的条件或不同呼叫类型的优先级。所指条款各有自己的适用条件。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [另查在网组呼的业务要求：建立时等谁确认？](group-call-setup-acknowledgement.md)
- [另查在网预建会话：建会话和启用媒体有何区别？](on-network-pre-established-session-setup-and-media-activation.md)
- [另查离网直通：有网络覆盖还能离网通话吗？](off-network-direct-path.md)
- [查按需预安排组呼的发起条件和 INVITE 头字段](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)
- [查在网按需预安排组呼的被叫流程](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
