# 参与 MCPTT 功能什么时候必须从出站 SIP 请求中移除位置正文？

§13.2.5 规定的是**改出站请求的正文**，不是拒绝入站请求。参与 MCPTT 功能（PF）收到 SIP 请求后，要把身份条件和消息内容放在一起判断。

**身份条件：下面两项中有一项成立即可。**

1. 看 SIP 头：`P-Asserted-Identity` 标识的公共用户身份，**不与**这个 PF 所服务的任何 MCPTT 用户关联。
2. 看 MCPTT 信息正文：请求带有 `Content-Type` 为 `application/vnd.3gpp.mcptt-info+xml` 的 MIME 正文，其中 `<mcptt-request-URI>` 所含的 MCPTT ID 标识的用户**由这个 PF 服务**。这是 XML 元素，不是 SIP 请求行的 `Request-URI`。

两项检查的不是同一个字段，第二项原文写的是肯定的 `served by`。第一项成立时，不必再找第二项的信息正文来满足身份条件。

**消息内容：以下三项必须同时成立。**

- `Accept-Contact` 有 `g.3gpp.mcptt` 特征标签。
- `Accept-Contact` 有 `g.3gpp.icsi-ref` 特征标签，且值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。
- `application/vnd.3gpp.mcptt-location-info+xml` MIME 正文中有 `<Request>` 或 `<Configuration>`。

条件齐备，PF **必须从出站 SIP 请求移除这份位置 MIME 正文**。第二项身份检查用的 `mcptt-info+xml` 正文并不是本条指定的移除对象。本条没有规定 SIP 响应码，也没有指示丢弃整条请求。

例如，`P-Asserted-Identity` 对应本 PF 服务的用户，第一项不成立；但 MCPTT 信息正文中的 `<mcptt-request-URI>` 也指向本 PF 服务的用户，第二项就成立。两个特征标签均符合、位置正文含 `<Configuration>` 时，仍须移除位置正文。若改为只含 `<Report>`，就不能据本条认定须移除，也不能反推它一定会保留。报告应另查[参与功能收到位置报告的程序](mcptt-report-reception.md)。

若要判断谁能发起查询或变更配置，分别查[参与功能收到客户端位置查询](mcptt-client-location-request.md)和[位置上报配置修改请求](mcptt-location-reporting-configuration-change.md)。

依据：[3GPP TS 24.379 V19.4.0 §13.2.5 开头，印刷页 578](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=579)；[两组条件与出站动作，印刷页 579](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=580)。
