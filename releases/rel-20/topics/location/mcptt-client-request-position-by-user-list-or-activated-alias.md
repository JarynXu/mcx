# 授权客户端查位置：请求发给谁，怎样指定目标、限定区域、对上返回的报告？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.3.3.2。获授权 MC 用户需要获取一个或多个 MCPTT 客户端的位置信息时，由请求方客户端构造 SIP MESSAGE。

## 投递给服务请求人的参与功能，目标用户不填在 Request-URI

请求方客户端按 TS 24.229 和 RFC 3428 构造 SIP MESSAGE。

它须把 Request-URI 设为服务该请求用户的参与 MCPTT 功能的公共服务身份（PSI）。P-Preferred-Service 须按 TS 24.229 编码 MCPTT ICSI（`urn:urn-7:3gpp-service.ims.icsi.mcptt`）；Accept-Contact 须用 `g.3gpp.icsi-ref` 携带同一值，并带 `require`、`explicit` 两个参数。P-Preferred-Identity 可选；若带，里面是公共用户身份。构造完毕须按 TS 24.229 发送。（§13.3.3.2；起句及步骤 1)–4)、9)：生成、服务标记和身份、目的地址、发送）

## 选目标有两种写法：MCPTT ID 清单，或一个已激活的功能别名

请求方要标明查哪些客户端的位置。步骤 5 要求在两种表示中选一种。

按人查：在 `application/resource-lists+xml` 正文的 `<resource-lists>/<list>/<entry>` 中，把各目标用户的 MCPTT ID 写入对应条目的 `uri` 属性（RFC 5366）。按别名查：在 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcpttinfo>/<mcptt-Params>/<anyExt>/<location-of-functional-alias-URI>` 中写一个已激活的功能别名 URI，由该别名标识被查的客户端。（§13.3.3.2；步骤 5) 起句及 i)、ii)：ID 清单与单个已激活功能别名二选一）

## RequestId 用来对上报告；refresh 另填

请求方在 `application/vnd.3gpp.mcptt-location-info+xml` 正文中描述本次取位置的请求。

须在根元素 `<location-info>` 内包含 `<Request>`，以其 `RequestId` 属性标识请求。步骤 6 后的注说明，对应报告在 `ReportId` 属性中回填这个值，用来把报告与请求对应起来。客户端还可以在 `<Request>` 上写 `refresh="true"`，这不是必填项。（§13.3.3.2；步骤 6) 及其 NOTE：RequestId 与 ReportId、步骤 7)：可选 refresh）

## 按区域筛目标用户：写区域对应的 TriggerId，再选区内或区外

请求方要给这次位置请求增加地理筛选条件。

可在位置请求正文的 `<location-info>/<Request>/<anyExt>` 下加入 `<LocationFilter>`。若加入，`<AreaIdentifier>` 填与该地理区域关联的 TriggerId；`<AreaIn>` 为 `true` 时只查区内的目标用户，为 `false` 时只查区外的目标用户。这里的 TriggerId 标识筛选用的区域，和本次请求的 RequestId 用途不同。（§13.3.3.2；步骤 8) 及 i)、ii)：可选过滤器、AreaIdentifier、AreaIn 的两种取值）

## 适用边界

这是请求方的报文，不是目标终端的位置报告，也不是修改目标终端的上报配置。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照 Stage 2：即时位置请求的参与方和目标标识](immediate-location-request-participants-and-targets.md)
- [另查 Stage 3：同样由授权客户端发 MESSAGE，改上报配置时正文和目标怎么写](mcptt-client-receive-or-request-reporting-configuration.md)
- [查本地 PF 怎样检查权限并处理目标](handle-authorized-client-location-information-request.md)
