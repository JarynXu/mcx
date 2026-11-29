# 参与功能向 MCPTT 客户端索要位置：SIP MESSAGE 的地址、头域和正文

参与 MCPTT 功能需要客户端 B 上报自己的位置时，须生成一条 SIP MESSAGE 发给 B。**请求行填对应 B 客户端身份的 URI，`mcptt-request-uri` 元素填 B 所属用户的 MCPTT ID。** 前者标出请求的目标客户端，后者写明用户身份。

| 位置 | 要填写的内容 |
| --- | --- |
| 请求行 `Request-URI` | 对应目标 MCPTT 客户端身份的 URI。 |
| `Accept-Contact` | 媒体特征标签 `g.3gpp.icsi-ref` 的值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 RFC 3841 同时带 `require` 和 `explicit` 参数。 |
| `P-Asserted-Service` | 值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。`require` 和 `explicit` 是上一行的参数。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文 | `<mcptt-request-uri>` 写 MCPTT 用户的 MCPTT ID。 |
| `application/vnd.3gpp.mcptt-location-info+xml` 正文 | `<location-info>` 根元素下放 `<Request>`。两种 MIME 正文都须包含。 |

按 3GPP TS 24.229 和 RFC 3428 生成请求，按 TS 24.229 发送。[TS 24.379 V19.4.0 §13.2.3.1 开头和第 1–3 步，印刷页 574](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=575)；[第 4–6 步和注，印刷页 575](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=576)。

该条的注说，参与功能可以先识别已激活某个功能别名的用户；按 §9A.2.2.2.8 可获知某一 MCPTT ID 激活了哪些别名。这是查找用户的办法。第 1–6 步没有要求先查别名、用别名替换用户 ID，或带一个别名字段。

## 哪一跳用这条规则？

这条规则描述 **参与功能 → 目标客户端**。参与功能收到[客户端发来的位置查询](mcptt-client-location-request.md)时，回 200、向另一参与功能转发查询、向请求者发回位置报告各有规则。[从另一服务器收到查询](mcptt-cross-server-location-request.md)也可能调用这里的终端请求。需要判断是否以及何时更新，回到对应的入站分支；这条构造规则不规定出站 `Request` 必须写 `refresh=true`。后续若收到报告，查[位置报告验权和转发](mcptt-report-reception.md)；发出请求不证明客户端已收到、已测量或已上报。
