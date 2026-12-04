# 远程请求私呼：可选优先级、接续模式和预建立起呼

Rel‑19 TS 24.379 V19.4.0（Stage 3）在网远程请求私呼。A 是请求用户，B 是收到请求并起呼的远端用户，C 是被邀请的用户。

## 请求端可以把优先级与接续模式放进控制 MESSAGE

A 的客户端已进入生成远程起呼请求的步骤。

在 mcptt-info 的 anyExt 中，A 的客户端可带 ric-app-level-priority（命名空间与优先级值，按 RFC 8101 和 MCPTT 业务配置），供 B 请求应用级优先级。可带 ric-commencement-mode，按 A 指示选 force-auto-mode、auto-mode 或 manual-mode，请求 C 的客户端采用相应接续模式。（§11.1.7.2.1；步骤 2(d)(ii)(D–E)）

## 按需分支可把优先级与接续模式放进初始 INVITE

B 的客户端收到终接远程起呼控制 MESSAGE，本地策略采用按需会话，并收到对应选项。

在初始 INVITE 中，可用 Resource-Priority 携带收到的 ric-app-level-priority 值。force-auto-mode 可映射为 Priv-Answer-Mode: Auto；auto-mode、manual-mode 可分别映射为 Answer-Mode: Auto、Answer-Mode: Manual。各头域均是 MAY，不是收到选项就必带。（§11.1.7.2.2；步骤 3(b–c)）

## 预建立分支须同时满足策略选择和会话可用

B 的客户端收到终接控制 MESSAGE；本地策略选择预建立会话，且有一个预建立会话可用。

B 的客户端必须调用 §11.1.1.2.2.1 向 C 发起私呼。notify-remote-user=false 时，不得提示 B 收到请求或起呼正在进行；这条进度约束没有附按需分支的 180/183 条件。（§11.1.7.2.2；步骤 4 和 4(a)）

## 预建立分支也允许传优先级，但原文元素名不一致

按预建立分支起呼，收到的 ric-app-level-priority 已设为命名空间与优先级值。

步骤 4(b) 允许在初始 REFER 带 Resource-Priority。触发条件写 ric-app-level-priority，取值句却写 ric-application-level-priority。保留两种原文拼写，不据此规定解析别名或统一字段。（§11.1.7.2.2；步骤 4(b)）

## 预建立分支的接续模式用初始 REFER

按预建立分支起呼，并收到相应的 ric-commencement-mode。

在初始 REFER 中，对 force-auto-mode 可带 Priv-Answer-Mode: Auto；对 auto-mode 或 manual-mode，可分别带 Answer-Mode: Auto 或 Answer-Mode: Manual。与按需分支映射相同，载体不同。（§11.1.7.2.2；步骤 4(c)）

## 适用边界

只核请求端可选字段及远端起呼时的处理，不重述基本权限、服务器路由或结果回送。可带头域不等于保证优先权或已经接通；不推定预建立会话不足时自动退回按需，也不替规范决定两个优先级元素写法的关系。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=493)。

## 相关主题

- [基础流程：角色、投递、结果回送](remotely-initiated-private.md)
- [预建立私呼发起](preestablished-private-origination.md)
- [按需私呼客户端发起](on-demand-private-client-origination-gates.md)
