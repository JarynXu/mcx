# 客户端请求替别人改位置上报规则：为什么收到 200 OK，目标配置却可能没变？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.2A：参与 MCPTT 功能（下称参与功能）收到来自 MCPTT 客户端的 SIP MESSAGE，内容是替换或修改位置上报配置。

## 资源不足或有拥塞风险：500 可选，Retry-After 也可选

参与功能因资源不足而无法处理请求，或存在拥塞风险。

此时必须跳过后续步骤。参与功能可以用 SIP 500 拒绝；若发 500，可在响应里带 Retry-After。本步没有要求逢资源不足必回 500。（§13.2.2A；步骤 1：两项条件、500 与 Retry-After 的 may、跳过后续步骤的 shall）

## 先找请求人：从 P-Asserted-Identity 的公共用户身份查 MCPTT ID

请求进入身份检查。

参与功能须用 SIP MESSAGE 的 P-Asserted-Identity 中的公共用户身份确定请求人的 MCPTT ID。这个绑定建立于业务授权时；找不到绑定或绑定已过有效期，就须回 SIP 404，Warning 头的警告文本以 141 开头，并停止处理整份请求。（§13.2.2A；步骤 2、注 1、步骤 3：公共用户身份绑定及无效分支）

## 同是 403：缺少目标列表消息体，与请求人无权发起，是不同拒绝原因

身份检查通过，参与功能尚未回复成功。

若缺少 application/resource-lists+xml 消息体，须回 SIP 403，Warning 文本以 192 开头。否则还须查请求人有无发起位置上报配置请求的权限；无权则回 SIP 403，Warning 文本以 194 开头。任一拒绝都终止整份请求；如何判定发起权限不在本规范范围内。（§13.2.2A；步骤 4、5 及注 2：请求级拒绝与发起权限）

## 先回复原 MESSAGE，再逐个处理目标

请求已通过上述整份请求的检查。

参与功能先按 TS 24.229 发 SIP 200 OK，再按列表逐个处理被请求的 MCPTT 客户端。每个目标由 application/resource-lists+xml 消息体中 resource-lists / list / entry 的 uri 属性标识。收到 200 OK 时，不能据此断定某个目标已获准改配置。（§13.2.2A；步骤 6 与步骤 7 起句：响应顺序和逐目标标识）

## 触发条件缺少 TriggerId：同一条件跨目标同值，不同条件分配不同值

请求的配置中，某些触发条件的 TriggerId 属性尚未赋值。

参与功能为这些条件补值：同一触发条件在所有目标 MCPTT 客户端使用相同的 TriggerId；不同触发条件使用不同值。这里处理的是未赋值的属性。（§13.2.2A；步骤 7(a)：未赋值条件及跨目标标识）

## 远端管理：副本只带当前目标，Request-URI 指向管理它的参与功能

当前参与功能不管理这个目标客户端的位置上报配置。

须确定管理该配置的参与功能的公共业务身份（PSI），用它作副本的 Request-URI；application/resource-lists+xml 消息体只保留当前目标用户。在 application/vnd.3gpp.mcptt-info+xml 消息体的 mcpttinfo / mcptt-Params / mcptt-calling-user-id 填步骤 2 识别的请求人身份，不填目标身份。将改写的 SIP MESSAGE 按 TS 24.229 发送；如何查到该 PSI 不在本规范范围内。（§13.2.2A；步骤 7(b)(i) 至 (iv) 及注 3：目的 PSI、单目标列表、请求人身份和转发）

## 本地管理：另查能否改这个目标；不通过就只跳过它

当前参与功能管理这个目标客户端的位置上报配置。

还须检查请求人是否有权修改该目标用户的配置。不通过，静默忽略此目标，不再为它执行后续步骤；不是再给原 MESSAGE 回一个 403。通过，才为该目标客户端转入 §13.2.2。如何判定这项逐目标授权不在本规范范围内。（§13.2.2A；步骤 7(c)(i)、(ii) 及注 4：本地逐目标授权、静默忽略及交接）

## 适用边界

这里处理的是改规则的请求，不是索取目标的当前位置。请求级 200 OK 不保证任何目标已经应用新规则。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [Stage 2 对照：客户端触发位置上报时，按人和按组分别怎样处理？](client-triggered-location-reporting-by-target.md)
- [Stage 2 对照：在单系统事件上报中，LMS 何时提供规则？](single-system-event-location-reporting-and-cancellation.md)
- [查授权客户端如何构造请求及目标列表](mcptt-client-receive-or-request-reporting-configuration.md)
- [查转给另一 PF 后怎样授权及处理](handle-mcptt-location-configuration-from-another-server.md)
- [查本 PF 授权通过后怎样下发](mcptt-location-reporting-configuration-to-client.md)
