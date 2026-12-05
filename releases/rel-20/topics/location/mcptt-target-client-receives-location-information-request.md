# 目标 MCPTT 终端收到位置请求：先发报告，再重置计时器

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.3.3.1 讲接收位置请求的目标 MCPTT 客户端。这里判断的是收到的消息，不是配置中的定时或事件条件。

## 识别请求：服务标签、内容类型和正文要同时匹配

目标客户端收到一条 SIP MESSAGE 请求。

三项都要匹配：① `Accept-Contact` 的媒体特性标签 `g.3gpp.icsi-ref` 为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；② `Content-Type` 为 `application/vnd.3gpp.mcptt-location-info+xml`；③ 同类型的 MIME 正文在根元素 `<location-info>` 内含 `<Request>`。仅凭服务标签或内容类型，不能区分这条请求与位置上报配置。（§13.3.3.1；接收条件 1)–3)：Accept-Contact、Content-Type 与正文中的 Request）

## 处理请求：按 §13.3.4 发送位置报告，随后重置计时器

收到的 SIP MESSAGE 满足上述三项条件。

目标 MCPTT 客户端须按 §13.3.4 发送位置报告，然后须重置 `minimumReportInterval` 计时器。条文顺序是先发报告、再重置，不是先重置计时器并等它到期才发报告。（§13.3.3.1；客户端步骤 1)：发送位置报告；2)：重置 minimumReportInterval）

## 适用边界

本条要求发送位置报告，具体发法交给 §13.3.4；它没有把 SIP 200 OK 当作位置报告，也没有列出一般 SIP 响应步骤。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [同版配置分支：收到 Configuration 后应用规则、启动计时器并回复 200](mcptt-client-receive-or-request-reporting-configuration.md)
- [同版角色说明：按已有规则上报与按显式请求上报各指什么](mcptt-location-configuration-at-service-authorization-and-reporting-roles.md)
- [查 PF 怎样构造发送到终端的 SIP MESSAGE](request-current-location-from-mcptt-client.md)
