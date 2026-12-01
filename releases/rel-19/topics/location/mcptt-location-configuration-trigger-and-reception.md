# MCPTT 业务授权后何时发位置配置，客户端收到配置后做什么？

**参与 MCPTT 功能需要取得位置时，在 MCPTT 业务授权成功后配置客户端。** 两个条件都在 TS 24.379 V19.4.0 §13.1。不能只凭授权成功就断定每次都要下发。配置里的筛选条件决定客户端何时上报；[参与功能明确索要位置、终端上报和位置的承载用途](mcptt-location-reporting-roles-and-bearer-use.md)另有说明。[§13.1，印刷页 572](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=573)。

## IMS 注册成功，等于位置配置下发了吗？

只看到 **IMS REGISTER/200**，不能证明 MCPTT 业务授权成功。业务授权入口可分别查同版 §7.3.2 的第三方 REGISTER 和[§7.3.3 的 PUBLISH](../identity/mcptt-publish-service-authorization.md)。§13.1 没规定这两种入口的先后，也没规定要等某一条 SIP 200 发完才发配置。

查实际下发，要看参与功能有没有[发出独立的配置 MESSAGE](mcptt-location-reporting-configuration-to-client.md)。[LMS 的 HTTP 注册 POST/201 和配置通知](lms-registration-configuration.md)是另一套接口；HTTP 201 不作这条 SIP 配置的证据。

## 客户端收到什么才按本条配置？

§13.3.2.1 写的是客户端**收到** SIP MESSAGE，且同时有以下三项：

- `Accept-Contact` 的 `g.3gpp.icsi-ref` 值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。
- `Content-Type` 头字段的值为 `application/vnd.3gpp.mcptt-location-info+xml`。
- 存在同类型的 MIME 正文，`<location-info>` 内有 `<Configuration>`。

条文把第二项头字段和第三项正文分别列出；只看到 XML 片段不等于这三个条件都齐备。这里保留该收件条的 `Content-Type` 字面，不以发送端的两种 MIME 正文推定 multipart 的具体布局或改变收件条件。

满足入口后，客户端须按 [`<ConfigScope>` 的值](mcptt-sip-location-configscope.md)替换或修改已存的 `<Configuration>` 内容，然后保存位置配置；注说明只需保存最近收到的位置上报配置。接下来须设置相应的上报触发条件，并启动 `minimumReportInterval` 计时器。[§13.3.2.1 开头、第 1–3 步和注，印刷页 579](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=580)。

本小条没有给出 `ConfigScope` 的缺省处理、逐项合并算法或额外 ACK；启动计时器也不证明已发第一份报告。
