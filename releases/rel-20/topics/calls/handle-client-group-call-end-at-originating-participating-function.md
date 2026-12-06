# 客户端结束预安排组呼：主叫侧参与功能收到的是 BYE 还是 REFER？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§10.1.1.3.3.1、10.1.1.3.3.2。这里的接收方是主叫侧参与 MCPTT 功能，来件来自 MCPTT 客户端。

## 按需会话：收到 BYE，走 §6.3.2.1.6

组呼使用按需会话，主叫侧参与功能收到客户端发来的 SIP BYE 请求。

参与功能须按 §6.3.2.1.6 处理。这里的 BYE 是收到的 SIP 请求本身。（§10.1.1.3.3.1；第 1 段：客户端请求的方法与参与功能须执行的流程）

## 预建立会话：收到 REFER，BYE 写在 Refer-To 的 URI 中

组呼使用预建立会话，主叫侧参与功能收到客户端发来的 SIP REFER，且 Refer-To 头字段内 URI 的 method 参数为 BYE。

参与功能须按 §6.3.2.1.7 处理。看报文时，先看请求行的方法 REFER，再看 Refer-To 中的 `method=BYE`；这不是一条 SIP BYE 请求。（§10.1.1.3.3.2；第 1 段：REFER、Refer-To 头内的 SIP URI 参数以及对应流程）

## 两种会话共用一个条件：何时还要取消发起人的隐式附属？

对上述任一来件，两项前提须同时满足：该组呼会话因收到远程发起的呼叫请求而建立，并且在该过程中已调用 §9.2.2.2.12 的隐式附属流程。

两项均成立，主叫侧参与功能须执行 §9.2.2.2.14，取消这场组呼发起人的隐式附属。收到结束请求本身不是充分条件；这里的取消对象也不是全组成员。（§10.1.1.3.3.1、§10.1.1.3.3.2；两节各自第 2 段：远程请求建呼、此前调用 §9.2.2.2.12、取消对象与 §9.2.2.2.14）

## 适用边界

这里说明主叫侧如何处理来件。不能据此判定所有成员均已离开或整场组呼已经释放。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从客户端看：离开预安排组呼时发什么，收到 BYE 又怎么处理？](leave-prearranged-mcptt-group-call-or-receive-bye-at-client.md)
- [继续看 §9.2.2.2.14：取消隐式附属时处理的是哪条记录？](../groups/complete-or-cancel-implicit-mcptt-group-affiliation.md)
- [对照控制侧发来的 BYE 怎样由被叫侧处理](handle-group-bye-at-terminating-participating-function.md)
- [对照离开时的请求与重入的会话标识映射](map-rejoin-invite-target-from-incoming-invite-or-refer-at-participating-function.md)
