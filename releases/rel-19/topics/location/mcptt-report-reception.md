# 参与 MCPTT 功能收到位置报告：何时验权，何时转给请求端？

先看**谁发来的**。两种程序都认同一个 `Content-Type`：`application/vnd.3gpp.mcptt-location-info+xml`，而且对应 MIME 正文的 `<location-info>` 根下必须有 `<Report>`。消息满足这两项，还不能决定是验权还是转发。

| 来自谁 | 还要判断什么 | 收到报告的参与 MCPTT 功能须做什么 |
| --- | --- | --- |
| MCPTT 客户端 | 按收到的 MCPTT ID 判断该用户是否有权**发送**位置报告。 | 用户有权时，按需使用位置。客户端进入或离开**紧急告警区域**，走 §6.3.2.4.1；进入或离开**组地理区域**，走 §6.3.2.4.2。两个条件分别判断。 |
| 另一 MCPTT 服务器 | `Report` 同时带 `ReportID` **属性**和 `<mcptt-reporting-uri>` **子元素**。 | 更新 SIP 请求行的 `Request-URI`，将报告转给**请求位置的客户端**。 |

例如，A 查 B 的位置。另一参与功能构造这份报告时，把 **B 的 MCPTT ID** 放在 `<mcptt-reporting-uri>`；收到报告的参与功能要转给 **A**。把正文里 B 的 URI 原样当作下一跳，会混淆“报告的是谁”和“报告给谁”。发送侧依据是 [§13.2.3.3 第 4(v)(D) 项，印刷页 578](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=579)，接收侧依据是[同页 §13.2.4.1 和 §13.2.4.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=579)。转发也不等于 A 已收到。

## 通用 XML 允许缺项，为什么接收时还要查？

- **报告关联哪次请求？** 通用 XSD 把 `ReportID`（字符串属性）和 `<mcptt-reporting-uri>`（URI 子元素）都列为可选。§F.3.3 另有具体要求：同一请求触发针对不同被查客户端的多个位置响应时，要用该 URI 标明报告者。即使某份 XML 通过校验，只要少了两项中的一项，就不能用 §13.2.4.2 认定此报告应当转发。语义说明用 `ReportId` 描述请求与报告的关联；接收条文和 XSD 实写 `ReportID`，这里不把两种拼法当作可互换。
- **有报告就是有经纬度吗？** 不是。通用类型要求 `<CurrentLocation>` 容器，容器里的 `<CurrentCoordinate>` 可选。§13.2.4.1 的注说 UE 报告含触发事件的标识，可以含位置信息；`<TriggerId>` 标明哪个触发条件已发生，不是关联请求的 `ReportID`。XSD 允许零到多个 `<TriggerId>`，不能从通用结构倒推出这是哪次越界。

[§F.3.2 报告类型，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[当前位置的可选子元素，页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[§F.3.3 请求与报告的字段含义，页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)。以上均为 3GPP TS 24.379 V19.4.0。

**别套错程序。** §13.2.4.1 没给出授权 ID 所在的 SIP 头，也没说报告一律保存；§13.2.4.2 没说如何算出新的 Request-URI，不能把没重述客户端验权解释成所有转发均免验权。若要查[控制功能收到组呼 INVITE](../groups/invite-location-report.md)、要[给话权 INFO 附位置](../calls/noncontrolling-floor-info-body.md)，或 [LMC 通过 HTTP 向 LMS 上报](lms-location-report-publish.md)，应读各自的程序。

若查的是含位置查询或配置的出站请求，而不是收到报告，见[参与功能何时移除位置正文](mcptt-outgoing-location-body-removal.md)。
