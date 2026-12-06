# 被叫收到预安排组呼 INVITE：何时可拒接，紧急状态和接听方式怎样确定？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.2。在网按需预安排组呼的被叫 MCPTT 客户端收到初始 SIP INVITE，须按 TS 24.229 [4] 的 IM CN 子系统多媒体会话终接流程及本节补充规则处理。

## 可拒接的三种情况；隐藏原因另需授权

收到初始 INVITE，客户端判断是否按步骤 1) 拒接。

满足任一条件即可拒接，不是必须拒接：客户端资源不足；针对该主叫功能别名的并发紧急组呼已达用户配置档中 `<FunctionalAliasList>` 下 `<MaxSimultaneousEmergencyGroupCalls>` 指定的上限；或有本规范范围外的其他理由。若按步骤 1) 拒接，须向参与 MCPTT 功能回应并停止本节余下步骤：一般用 TS 24.229 [4] 的适当拒绝码及 §4.4.2 的警告文本；若用户获准限制披露失败原因，也可用不带警告文本的 SIP 480（Temporarily unavailable）。（§10.1.1.2.1.2；初始 INVITE 接收引导句；步骤 1)a)–c)、2)）

## 同一重组的其他组成组来电：什么时候应附 Warning 196？

来电属于临时组或基于预配置组的重组；客户端是多个组成组的已归属成员，并选择接听经另一个组成组收到的同一临时组或重组的另一条 INVITE。

客户端应拒绝当前 INVITE，并附警告文本 `196 user participates under another constituent group`。它从 MCPTT 信息正文的 `<associated-group-id>` 得知来电关联的组成组。步骤 1A) 是 should；步骤 2) 的响应分支明写“rejected in step 1)”，并非把 196 改成统一的 480。（§10.1.1.2.1.2；步骤 1A)、NOTE 1；对照步骤 2) 的触发条件）

## 资源优先级头必须检查，如何据此行动并未在这里规定

客户端继续处理收到的 INVITE。

须检查报文是否含 `Resource-Priority`。若有，客户端可据此采取其他动作，具体动作在本规范范围外。注 2 另说，来电若带紧急或紧迫险情指示，客户端可以通过本规范范围外的方式选择接受；指示不等于强制接听。（§10.1.1.2.1.2；NOTE 2；步骤 3)）

## 紧急标志为 true：界面应提示，三个状态必须更新

收到的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<mcpttinfo>` 下的 `<mcptt-Params>` 含 `<emergency-ind>`，其值为 `true`。

应提示这是紧急组呼，显示 `<mcptt-calling-user-id>` 中发起人的 MCPTT ID 和 `<mcptt-calling-group-id>` 中处于紧急状态的组 ID；若 `<alert-ind>` 为 `true`，还应显示紧急告警及相关信息。状态更新是须执行的：紧急组状态设为 `MEG 2: in-progress`，紧迫险情组状态设为 `MIG 1: no-imminent-peril`，紧迫险情组呼状态设为 `MIGC 1: imminent-peril-gc-capable`。（§10.1.1.2.1.2；开头指示定义 1)；步骤 4)a)i)–iii)、4)b)–d)）

## 未走紧急分支，再看紧迫险情；不能把两组动作叠加

步骤 4) 末尾是 otherwise：若不走该紧急分支，而上述 MCPTT 信息正文的参数中 `<imminentperil-ind>` 为 `true`，进入步骤 5)。

应向用户提示这是紧迫险情组呼，显示发起人的 MCPTT ID（`<mcptt-calling-user-id>`）和处于该险情的组 ID（`<mcptt-calling-group-id>`）。须将紧迫险情组状态设为 `MIG 2: in-progress`。不能把紧急分支里的另外两个复位动作搬到这里。（§10.1.1.2.1.2；开头指示定义 2)；步骤 4)d) 后的 otherwise、5)a)i)–ii)、5)b)）

## 一般来电信息哪些可显示？远程发起提示查元素是否存在

客户端判断是否额外向用户显示邀请方或请求来源。

可显示邀请方的 MCPTT ID，也可显示其功能别名。收到的 MCPTT 信息正文只要含 `<remotely-initiated-call-request-ind>`，就可提示本次来电由远程发起的呼叫请求触发。步骤 6B) 查元素是否存在，没有另写值必须为 true；这与步骤 4)、5) 对各自标志值的检查不同。（§10.1.1.2.1.2；步骤 6)、6A)、6B)）

## Answer-Mode 与本端设置一致，或本端允许本次按另一种模式接听

被叫读取收到的 `Answer-Mode` 和本机 MCPTT 业务的接听设置。

头字段为 `Auto`：本端设为自动，或设为手动但允许本次自动接听，均须执行 §6.2.3.1.2 的自动接听流程。头字段为 `Manual`：本端设为手动，或设为自动但允许本次手动接听，均须执行 §6.2.3.2.2 的手动接听流程。只有在本端允许时，才可用上述第二种组合跨过设置差异。步骤 7)、8) 没有用这四种组合为未携带该头字段的呼叫指定默认模式。（§10.1.1.2.1.2；步骤 7)a)–b)、8)a)–b)）

## 发出 200 OK 时可以订阅会议事件，不是接听前置条件

被叫客户端发出了对本次 INVITE 的 SIP 200（OK）响应。

此时客户端可按 §10.1.3.1 订阅会议事件包。步骤 9) 用的是 may；它不要求客户端先订阅才能发 200。（§10.1.1.2.1.2；步骤 9)）

## 适用边界

本页只讲被叫客户端处理初始 INVITE。显示提示、设置状态、按某种方式接听和订阅会议事件是不同动作；不据此断定用户已看到提示、会话已建立或媒体已接通。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [区分指定别名的并发紧急组呼上限与用户同时接收组呼的 N6 上限。](../identity/mcptt-user-profile-count-limits.md)
- [对照 Stage 2：对组成组的归属和对重组组的归属有什么区别。](../groups/new-affiliation-during-preconfigured-group-regroup.md)
- [对照 Stage 1 的组呼建立确认条件，不把它等同于本端选用自动接听。](group-call-setup-acknowledgement.md)
- [对照主叫怎样构造初始 INVITE 正文](compose-on-demand-prearranged-group-invite-body-at-client.md)
- [对照这条被叫流程的组呼类型](find-mcptt-group-call-procedures-by-network-and-call-type.md)
