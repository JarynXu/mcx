# MCPTT 客户端怎样发 SIP 位置配置修改请求？

A 是获准提出配置修改的 MC 用户。要替换或修改一个或多个目标 MCPTT 客户端的位置上报配置，A 的 MCPTT 客户端须生成 SIP MESSAGE。**`Request-URI` 写服务 A 的参与 MCPTT 功能的公共业务标识（PSI），目标的 MCPTT ID 写在名单正文。** 例如名单可列目标客户端对应的 B、C 两个用户。目标配置归谁管，是参与功能收件后另行判断的事。

| 位置 | 这一跳写什么 |
| --- | --- |
| `P-Preferred-Service` | 须带 MCPTT 的 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 TS 24.229 编码，依 RFC 6050 写入这个头字段。 |
| `Accept-Contact` | 须带媒体特征标签 `g.3gpp.icsi-ref`，值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 RFC 3841 同时带 `require`、`explicit`。 |
| `P-Preferred-Identity` | 可带一个公共用户标识（PUI），按 TS 24.229。此处写的是可选的首选身份头，不是参与功能验权所用的 `P-Asserted-Identity`。 |
| `application/resource-lists+xml` | 须带这个名单正文。按 RFC 5366，在 `resource-lists/list/entry` 的各个 `uri` 属性放**被请求改配置的 MCPTT 用户 ID**，例如分别放 B 和 C 的 MCPTT ID。 |
| `application/vnd.3gpp.mcptt-location-info+xml` | 须另带这个位置正文，在 `<location-info>` 根下含 `<Configuration>`。名单和配置是两种必带的 MIME 正文。 |

按 TS 24.229 和 RFC 3428 生成请求，按 TS 24.229 发送。[TS 24.379 V19.4.0 §13.3.2.2 开头和第 1–7 步，印刷页 580](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=581)。

这一步只构造并发出 A 的请求。下一跳查[参与功能收件、验权和转发](mcptt-location-reporting-configuration-change.md)：若要把副本交给另一个参与功能，才会把 `Request-URI` 改成管理该目标配置的参与功能的 PSI。[参与功能向目标客户端发配置](mcptt-location-reporting-configuration-to-client.md)又是另一条 MESSAGE。不能用 A 的首选身份、发送动作或报文格式推定授权已通过、配置已送达或已生效。
