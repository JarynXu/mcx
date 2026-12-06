# 控制功能发来组呼 BYE：被叫侧参与功能执行哪条流程，何时撤销发起者的隐式组归属？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§10.1.1.3.4.1–.2。这里是控制 MCPTT 功能（CF）发来 SIP BYE 请求，被叫侧参与 MCPTT 功能（PF）接收。先区分按需和预建立会话；两种会话另有相同的隐式归属撤销条件。

## 按需组呼：收到控制功能的 BYE，执行 §6.3.2.2.8.1

组呼使用按需会话，被叫侧 PF 收到 CF 发来的 SIP BYE 请求。

被叫侧 PF 须执行 §6.3.2.2.8.1。这里的接收方是参与功能，不是收到 BYE 的 MCPTT 客户端。（§10.1.1.3.4.1；首段：请求方向和按需处理入口）

## 预建立会话：先用 MCPTT 会话 ID 确认用户，再按 §6.3.2.2.8.2 处理

被叫侧 PF 收到 CF 的 SIP BYE 请求，且 MCPTT 会话 ID 指向的用户与这个 PF 之间已有预建立会话。

满足这两个条件，被叫侧 PF 须执行 §6.3.2.2.8.2。仅凭 PF 上存在某条预建立会话，不能选这个分支。（§10.1.1.3.4.2；首段：会话 ID 所指用户、与本 PF 的预建立会话及所引条款）

## 撤销发起者的隐式组归属，要回看建立组呼时发生的两件事

该组呼会话是因收到远程发起的呼叫请求而建立的，且在该过程中调用过 §9.2.2.2.12 的隐式归属流程。

两个条件同时成立，被叫侧 PF 须执行 §9.2.2.2.14，撤销这次组呼发起者的隐式组归属。按需和预建立两条分支都写了这条要求；对象是发起者，不是所有组成员。（§10.1.1.3.4.1、§10.1.1.3.4.2；两条各自的第二段：远程请求建会话且曾调用 §9.2.2.2.12；依 §9.2.2.2.14 撤销）

## 适用边界

本条给出被叫侧 PF 的处理入口。它没有规定会话 ID 不匹配时回什么 SIP 状态码，也没有规定每次收到 BYE 都要拆掉整条预建立会话。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查被引用的 §9.2.2.2.14 如何定位隐式加入的归属条目。](../groups/complete-or-cancel-implicit-mcptt-group-affiliation.md)
- [区分被叫侧 PF 收到控制功能的 BYE 和客户端收到释放组呼的 BYE。](leave-prearranged-mcptt-group-call-or-receive-bye-at-client.md)
- [对照客户端怎样请求始发侧拆话](handle-client-group-call-end-at-originating-participating-function.md)
- [区分控制侧拆话与被叫优先重邀的成功回包](return-client-priority-reinvite-ok-at-terminating-participating-function.md)
