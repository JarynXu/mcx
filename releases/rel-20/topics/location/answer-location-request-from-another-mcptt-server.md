# 另一台 MCPTT 服务器来查位置：什么时候问终端，实际报告发给谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.3.3：接收侧的参与 MCPTT 功能（PF）处理另一台 MCPTT 服务器发来的位置查询 SIP MESSAGE。对入站消息回 200 OK 与发出位置报告，是两个不同动作。

## 资源不足或有拥塞风险：可回 500，须停止后续处理

PF 因资源不足而无法处理请求，或存在拥塞风险。

PF 须跳过本条余下步骤。它可以回 SIP 500（Server Internal Error）；若回 500，还可以按 RFC 3261 带 Retry-After。这两项都不是必选。（§13.2.3.3；步骤 1：资源条件、可选 500 和 Retry-After、跳过余下步骤）

## 先从 P-Asserted-Identity 查出请求人，再回 200 OK

请求未进入资源不足或拥塞分支。

PF 须从入站 MESSAGE 的 `P-Asserted-Identity` 头字段取得公共用户身份，据此确定请求用户的 MCPTT ID；两者在业务授权时绑定。然后按 TS 24.229 向该 MESSAGE 回 SIP 200 OK。逐目标授权在这之后，不能把 200 OK 当作已经收到目标位置。（§13.2.3.3；步骤 2 及注 1：身份来源和绑定时机；步骤 3、4：先响应，再处理目标）

## 按名单逐个查：目标用户是否同意向请求用户提供自己的位置

PF 已回复入站 MESSAGE，开始处理其中的目标。

在 `application/resource-lists+xml` 正文中，每个目标由 `<resource-lists>/<list>/<entry>` 的 `uri` 属性标识。PF 逐个检查目标 MC 用户是否已授权向请求 MC 用户提供自己的位置。未获授权就静默忽略该目标，不再为这个客户端执行后续步骤；规范不规定用户如何授权。（§13.2.3.3；步骤 4 起句、4 i) 及注 2：目标标识和逐目标共享授权）

## 三种情况要立即向目标客户端取新位置

目标通过共享授权；PF 检查已存位置和请求中的刷新要求。

没有该目标的位置，或 `application/vnd.3gpp.mcptt-location-info+xml` 正文的 `<Request>` 带 `refresh="true"`，须按 §13.2.3.1 请求目标立即更新。即使没有显式要求刷新，已存位置的年龄超过实现设定的阈值时也须请求更新。两处均要求等待实现决定的一段时间，收到报告时保存或更新位置；这两步没有规定等不到报告时改发哪种响应。（§13.2.3.3；步骤 4 ii)：无缓存或请求刷新；4 iii)：已存位置过旧；均交接 §13.2.3.1）

## 带区域筛选时：要区内却在区外，要区外却在区内，都跳过后续

入站位置正文的 `<Request>` 含 `<LocationFilter>`。

区域由 `<AreaIdentifier>` 中的 TriggerId 指定。`<AreaIn>` 为 true 而目标在区外，或为 false 而目标在区内，条文均要求跳过本流程的剩余步骤，因而不进入后面的报告构造。A 分支写的是 `<LocationFilter>` 的 `<AreaIn>`，B 分支额外写到 `<anyExt>`；不要据此把两行改写成相同的 XML 路径。（§13.2.3.3；步骤 4 iv) A)、B)：区域标识、两种方向及两行的层级写法）

## 另发 MESSAGE：地址指向请求方的 PF；报告写目标的身份和位置

处理进入步骤 4 v)，PF 为当前目标构造出站报告。

PF 按 TS 24.229 和 RFC 3428 构造新的 SIP MESSAGE，`Request-URI` 写与请求用户关联的参与 MCPTT 功能的公共服务身份（PSI）。在 `application/vnd.3gpp.mcptt-location-info+xml` 正文的 `<location-info>/<Report>` 中，`ReportID` 属性取入站请求的 `RequestID`；`<CurrentLocation>` 放目标客户端的当前位置，`<mcptt-reporting-uri>` 放该目标的 MCPTT ID。位置表示为小区 ID、地理坐标等何种信息取决于配置及实现；PF 按 TS 24.229 发出这份请求。（§13.2.3.3；步骤 4 v) A)–E) 及注 3：返回 PSI、关联标识、当前位置、目标身份和发送）

## 适用边界

本条查目标用户的位置，不是替目标改上报配置。等待时长、缓存过期阈值不由本条统一规定。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [同版 Stage 3 对照：另一台服务器要改上报配置，而不是查位置时，请求人身份从哪里读？](handle-mcptt-location-configuration-from-another-server.md)
- [另看 Stage 2：跨 MC 系统按需查位置，两侧 LMS 如何处理？](cross-system-on-demand-location-procedure.md)
- [查发起方的 PF 怎样按目标分流及转发请求](handle-authorized-client-location-information-request.md)
- [查对端 PF 向其服务的终端发送什么](request-current-location-from-mcptt-client.md)
