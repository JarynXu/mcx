# MCPTT 终端：收到位置上报配置怎么处理，替别人申请改配置又发给谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.3.2.1 讲目标 MCPTT 客户端怎样接收配置，§13.3.2.2 讲获授权用户的 MCPTT 客户端怎样发起配置变更。两种角色都用 SIP MESSAGE，动作不同。

## 收件：同时看服务标记、内容类型和 XML 元素

MCPTT 客户端收到 SIP MESSAGE 请求，要判断它是否属于 §13.3.2.1 的配置处理分支。

三项要同时满足：① `Accept-Contact` 里的媒体特性标记 `g.3gpp.icsi-ref` 为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；② `Content-Type` 为 `application/vnd.3gpp.mcptt-location-info+xml`；③ 同类型的 MIME 正文里，`<location-info>` 包含 `<Configuration>`。单看服务标记不能认出配置。（§13.3.2.1；接收条件 1)–3)：Accept-Contact、Content-Type、MIME 正文）

## 应用配置：按 ConfigScope 改规则，设触发、启动计时器并回 200

收到满足 §13.3.2.1 三项条件的配置 MESSAGE。

客户端须按 `<ConfigScope>` 的值替换或修改已存的 `<Configuration>` 内容，再保存位置配置。条文注释说只需保存最近一次收到的配置；这不等于每次都要整份替换。客户端还须按配置设置上报触发条件，启动 `minimumReportInterval` 计时器，并按 TS 24.229 生成 SIP 200 (OK)，向 MCPTT 服务器发回。（§13.3.2.1；then the MCPTT client 1) 和紧随其后的 NOTE；2)–5)）

## 发件：服务标识必填，首选用户身份可选

获授权 MC 用户的 MCPTT 客户端请求替换或修改一个或多个 MCPTT 客户端的位置上报配置。

客户端须按 TS 24.229 和 RFC 3428 构造 SIP MESSAGE。`P-Preferred-Service` 须带按 TS 24.229 编码的 MCPTT ICSI（`urn:urn-7:3gpp-service.ims.icsi.mcptt`）；`Accept-Contact` 须用 `g.3gpp.icsi-ref` 携带该值，并带 `require`、`explicit` 两个头字段参数。`P-Preferred-Identity` 可选；若带，内容是公共用户身份。（§13.3.2.2；构造请求的起句及 1)–3)：RFC 6050、RFC 3841、可选公共用户身份）

## 投递地址写服务侧 PSI，要改谁写进名单

获授权用户的客户端准备发出配置变更 MESSAGE，目标可以是一人或多人。

`Request-URI` 须写服务于该 MCPTT 用户的参与 MCPTT 功能的公共服务身份（PSI）。请求另带两种正文：`application/resource-lists+xml` 在 `<resource-lists>/<list>/<entry>` 的每个 `uri` 属性里写对应目标用户的 MCPTT ID（按 RFC 5366）；`application/vnd.3gpp.mcptt-location-info+xml` 在根元素 `<location-info>` 中携带 `<Configuration>`。客户端须按 TS 24.229 发出请求。目标用户 ID 不是这个请求的投递地址。（§13.3.2.2；4) Request-URI；5) 资源清单；6) 位置配置正文；7) 发送）

## 适用边界

这里的 200 (OK) 是目标客户端对所收配置消息的响应，不是位置报告。这两条没有规定注册成功就下发配置。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [Stage 2：单系统由谁提供初始或更新规则？与“注册事件触发上报”分开看](single-system-event-location-reporting-and-cancellation.md)
- [Stage 2：配置的对象、触发条件和上报内容各指什么？](location-reporting-roles-and-configuration.md)
- [查 PF 下发配置的格式及发送端规则](mcptt-location-reporting-configuration-to-client.md)
- [查 PF 如何接收客户端请求并逐个处理目标](mcptt-client-request-to-change-location-reporting-configuration.md)
