# 客户端查他人位置：PF 先回 200，什么时候转发、刷新或发回位置？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.3.2。请求方的参与 MCPTT 功能（PF）收到客户端查询位置信息的 SIP MESSAGE。先处理整份请求，再按目标区分本地和远端。

## 资源或拥塞：必须停止，500 和 Retry-After 可选

PF 因资源不足而无法处理请求，或存在拥塞风险。

PF 须跳过其余步骤。它可以用 SIP 500 拒绝；若发 500，可以带 Retry-After。（§13.2.3.2；步骤 1：资源或拥塞分支）

## 识别请求人：用 P-Asserted-Identity 查业务授权时的绑定

PF 进入请求人身份检查。

用 P-Asserted-Identity 里的公共用户身份确定请求人的 MCPTT ID。二者在业务授权时绑定（注 1）。没有绑定或绑定过期，PF 须回 404，Warning 头的警告文本以 141 开头，停止处理整份请求。（§13.2.3.2；步骤 2、注 1、步骤 3：绑定及 404）

## 查能不能发起位置查询：两种 403，之后才回 200

请求人身份已确定，PF 正处理收到的 MESSAGE。

消息缺少 `application/resource-lists+xml` 正文，须回 403，Warning 文本以 192 开头；请求人无权发起位置查询，则须回 403，Warning 文本以 193 开头。这两种拒绝都停止后续处理。通过检查，PF 须先按 TS 24.229 生成并发送 200 OK，然后才确定目标。怎样判断发起权限不在本规范范围内。（§13.2.3.2；步骤 4、5、注 2：目标列表与发起权限、步骤 6 先响应，步骤 7 后确定目标）

## 查的是谁：按清单条目，或按已激活的功能别名

PF 在步骤 7 确定被查询的客户端。

一条路径按清单每个 `<entry>` 的 `uri` 取目标；步骤 7(a) 的原文字面为 `<resource-list>/<list>/<entry>`。另一条路径从 `application/vnd.3gpp.mcptt-info+xml` 的 `<mcpttinfo>/<mcptt-Params>/<anyExt>/<location-of-functional-alias-URI>` 取别名，按 §9A.2.2.2.7 向拥有该别名的 MCPTT 服务器确定激活状态，列出已激活它的每个客户端。步骤 7(b) 给出别名路径，但步骤 4 对缺少清单正文的拒绝没有写别名例外；不能把步骤 7(b) 当作跳过步骤 4 的规则。（§13.2.3.2；步骤 7(a)、7(b)，对照步骤 4）

## 远端管理：转给管该目标的 PF，名单只留当前用户

步骤 7A 逐个处理目标；当前 PF 不管理这个目标的位置。

确定目标侧 PF 的公共服务身份（PSI），用它替换请求副本的 Request-URI；将清单正文缩为当前目标用户。按 TS 24.229 发出该副本，跳过后面的步骤，不把本地取数、过滤及回报流程接在这个远端分支后面。如何找出 PSI 不由本规范规定。（§13.2.3.2；步骤 7A(a) 及注 3：改写地址和单目标清单、转发、跳过）

## 本地管理：目标用户是否允许向这个请求人分享？

目标的位置由当前 PF 管理。

PF 须评估目标用户是否已授权把自己的位置提供给请求人。未获授权，静默忽略这个目标，不再对它执行后续步骤。发起查询的权限与取得特定目标位置的权限不是一回事。逐目标授权的实现方式不在本规范范围内。（§13.2.3.2；步骤 7A(b)(i) 和注 4：授权方向及静默跳过的对象）

## 要不要找终端更新：看是否无缓存、显式刷新或缓存太旧

本地目标通过分享授权，PF 准备使用它的位置。

没有已存位置，或位置请求正文 `<Request>` 的 `refresh` 属性为 `true`，PF 须按 §13.2.3.1 向该目标请求立即更新。另有一项检查：已有位置超过实现设定的时效阈值，也须请求立即更新。两项都要求等待终端报告，收到后存储或更新位置。阈值和等待时长由实现决定；这两项没有规定超时后的替代结果。（§13.2.3.2；步骤 7A(b)(ii)、(iii)：立即请求、等待与收到后更新）

## 区域过滤：要区域内却在外，或要区域外却在内，均不往下发报告

收到的 `application/vnd.3gpp.mcptt-location-info+xml` 正文中，`<Request>` 包含 `<LocationFilter>`。

区域用 `<AreaIdentifier>` 的 TriggerId 内容标识。若 `<AreaIn>` 为 `true` 而目标在区域外，或为 `false` 而目标在区域内，PF 跳过余下步骤。该分支判断的是目标，不是请求人。（§13.2.3.2；步骤 7A(b)(iv) A、B：两个不匹配的组合）

## 回报：MESSAGE 发给请求人，正文标明目标并关联原请求

本地目标进入步骤 7A(b)(v)，PF 要返回它的位置。

另发 SIP MESSAGE，Request-URI 取绑定到请求人 MCPTT ID 的公共用户身份。位置正文 `application/vnd.3gpp.mcptt-location-info+xml` 在 `<location-info>` 下带 `<Report>`；本步写作 `ReportID` 属性取原请求的 `RequestID` 属性值。`<CurrentLocation>` 装目标当前位置信息，报告内的 `<mcptt-reporting-uri>` 装目标的 MCPTT ID。位置表示形式取决于配置和实现，可为小区 ID 或地理坐标等。按 TS 24.229、RFC 3428 生成请求，按 TS 24.229 发送。（§13.2.3.2；步骤 7A(b)(v) A–E、注 5：报告的地址、关联、内容与发送）

## 适用边界

查询位置不等于改位置上报配置。200 OK 是对查询 MESSAGE 的响应，不承诺任何目标已经授权分享、位置已经刷新或报告已经送达。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [同版另一个请求：替别人改上报规则，为什么拒绝原因与查询位置不同？](mcptt-client-request-to-change-location-reporting-configuration.md)
- [同版 MCPTT 信令：PF 配置上报条件和显式索取位置有什么区别？](mcptt-location-configuration-at-service-authorization-and-reporting-roles.md)
- [查发起客户端怎样填写目标、请求标识与关联值](mcptt-client-request-position-by-user-list-or-activated-alias.md)
- [查另一服务器如何授权、按需取新位置并发回报告](answer-location-request-from-another-mcptt-server.md)
- [查本地目标怎样收到 PF 的位置请求](request-current-location-from-mcptt-client.md)
