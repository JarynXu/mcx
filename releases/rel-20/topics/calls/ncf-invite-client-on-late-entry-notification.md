# 组呼正在进行，非控制功能在什么情况下要主动邀请客户端迟入？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.1.5.3.2。触发这条流程的是**非控制 MCPTT 功能（NCF）接到通知**：某个 MCPTT 客户端刚归属于组，或者该客户端从覆盖区外返回。收到其中一种通知后，NCF 须按 §10.1.1.5.1 邀请**这个客户端**加入正在进行的 MCPTT 组呼。

这里是 NCF 发起邀请，不是 NCF 收到重入 INVITE 后回 200。本条的注释只谈恢复覆盖的情形：本规范不规定 MCPTT 功能如何获知客户端从覆盖区外返回，不能据此指定负责探测的网元或上报协议。

## 适用边界

不能从客户端恢复覆盖一事断定 NCF 已接到通知，也不能从有邀请要求断定邀请已送达或客户端已成功入会。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.3.2 正文及注。

相关：[NCF 发出的客户端邀请怎样构造](ncf-invite-clients-and-compose-offer.md)；[对照：控制功能发起迟入邀请时引用哪条流程](cf-initiate-late-entry-after-affiliation-or-coverage-return.md)；[对照：NCF 接收重入 INVITE 的终接流程](ncf-rejoin-contact-and-conference-notify.md)。
