# 预安排组呼的初始 INVITE：正文标识谁，什么时候带位置报告？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.1，发起客户端构造按需预安排组呼的初始 SIP INVITE。以下是步骤 14)–17)：先填组呼信息，再附 SDP 和按条件需要的内容，最后发送。

## 呼叫哪个组、从哪个客户端发起，分别有字段

发起客户端生成初始 INVITE 的 MCPTT 信息正文。

须带 `application/vnd.3gpp.mcptt-info+xml`。在 `<mcpttinfo>` 的 `<mcptt-Params>` 内，`<session-type>` 为 `prearranged`，`<mcptt-request-uri>` 为目标组标识，`<mcptt-client-id>` 为发起客户端的 MCPTT client ID。不要在这份正文里补上主叫用户的 MCPTT ID：注 2 说明，发起侧参与 MCPTT 功能在它发出的 INVITE 正文中才插入该用户 ID。（§10.1.1.2.1.1；步骤 14) 引导句、14)a)–c)；注 2）

## 呼叫重组后的组时，还要写一个组成组

目标组标识指向临时组，或指向基于预配置组形成的重组组。

须用 `<associated-group-id>` 写一个组成组的 MCPTT group ID，客户端是该组成组的成员。它不是用来替换 `<mcptt-request-uri>` 的。若用户选择了临时组标识（TGI）或基于预配置组的重组组标识，且自己是多个组成组的成员，客户端从中选一个。注 3 区分组信息的来源：对用户属于其组成组的临时组，见 TS 24.481 [31]；对基于预配置组、用户既是相关组成组成员又已附属的重组，见本规范 §16。（§10.1.1.2.1.1；步骤 14)b)、14)d)；注 3、注 4）

## 知道有活动别名，不等于每次都带别名

客户端知道有活动功能别名，并且本次初始 INVITE 要携带活动别名。

在 `<anyExt>` 中带 `<functional-alias-URI>`，取值是本次使用的功能别名 URI。注 5 指向 §9A.2.1.3：客户端通过该流程了解某个 MCPTT ID 已激活哪些功能别名。（§10.1.1.2.1.1；步骤 14)e)；注 5）

## 谁要求了优先级、呼叫是否由远端触发，是两件事

客户端判断该放哪些 `<anyExt>` 扩展字段。

若 MCPTT 用户请求了应用优先级，`<user-requested-priority>` 取用户给出的值。若本次呼叫请求源于收到的远端发起呼叫请求，须带 `<remotely-initiated-call-request-ind>` 并设为 `true`。两个条件分别判断。（§10.1.1.2.1.1；步骤 14)f)、14)g)）

## SDP 必带；隐式话权请求和发话位置许可决定是否须附位置

同一份初始 INVITE 要发往 MCPTT 服务器。

客户端须带 SDP offer，按 TS 24.229 [4] 并遵循 §6.2.1 的补充规定。若需要隐式话权请求，须按 §6.4 指明。此时，若主叫用户 MCPTT ID 对应用户配置档的 `<ruleset>` 中 `<allow-location-info-when-talking>` 为 `true`，还须带 `application/vnd.3gpp.mcptt-location-info+xml`，其根元素 `<location-info>` 中含 `<Report>`（配置档见 TS 24.484 [50]）。客户端按 TS 24.229 [4] 向 MCPTT 服务器发送该 INVITE。（§10.1.1.2.1.1；步骤 15)、16)、16)a)、17)）

## 适用边界

这是发起客户端发出的请求，不是参与 MCPTT 功能转出的下一份请求。正文包含优先级、话权指示或位置报告，都不等于优先级生效、话权已授予或位置已送达。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查注 5 所引流程：客户端怎样得知已激活的功能别名。](../identity/query-mcptt-functional-alias-status-from-client.md)
- [查用户档里控制申请话权时发送位置的字段。](../identity/mcptt-user-profile-location-when-talking.md)
- [区分业务上的远端发起呼叫与此处 INVITE 的指示字段。](remotely-initiated-mcptt-call.md)
- [查 INVITE 发起条件和头字段](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)
- [查发出 INVITE 后如何处理响应](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)
- [查受邀端收到初始 INVITE 后的处理](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
