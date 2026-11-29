# 参与功能向 MCPTT 客户端发位置上报配置：四处身份、TriggerId 与保存

参与 MCPTT 功能**可以**用 SIP MESSAGE 为目标客户端 B 设置位置上报。选用这一做法时，须按本条填入配置、发送，并保存 B 的配置。本条没有把此动作定为注册或业务授权后必做的一步。[何时触发配置、客户端收件后怎么处理](mcptt-location-configuration-trigger-and-reception.md)另见 §13.1 和 §13.3.2.1。

## 请求行和正文各写谁？

| 位置 | 值 |
| --- | --- |
| 请求行 `Request-URI` | 与目标 MCPTT 客户端 B 身份对应的公共用户标识（PUI）。 |
| `P-Asserted-Identity` | 发送配置的参与 MCPTT 功能的公共业务标识（PSI）。 |
| `application/vnd.3gpp.mcptt-info+xml` 中的 `<mcptt-request-uri>` | 接收配置的 MCPTT 用户的 MCPTT ID。 |
| 可选的 `mcpttinfo/mcptt-Params/mcptt-calling-user-id` | 提出配置请求的用户的身份，可用 `application/vnd.3gpp.mcptt-info+xml` 正文带上。第 8 步没有把它写成必填，也没说要再增加一个固定的 MIME part。 |

另须有 `Accept-Contact`，把媒体特征标签 `g.3gpp.icsi-ref` 设为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 RFC 3841 带 `require`、`explicit` 两个参数。`P-Asserted-Service` 的值也是 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；这两个参数是 `Accept-Contact` 的。

除必带的 MCPTT 信息正文外，还须带 **`application/vnd.3gpp.mcptt-location-info+xml`**，在 `<location-info>` 根元素下用 `<Configuration>` 装要下发的配置。[向终端索要一份位置报告](mcptt-location-request-to-client.md)用的是 `<Request>`，不能拿来代替这里的 `<Configuration>`。

## TriggerId 在哪里复用？发送后做什么？

在定义了 `TriggerId` 的触发条件子元素上，须带该属性。原先分配的值仍存在且有效时，就继续用原值；否则生成新的唯一值。第 5 步没有要求给未定义此属性的子元素补一个，也没规定怎样判定有效或唯一范围。[入站客户端配置请求第 7(a) 项](mcptt-location-reporting-configuration-change.md)规定的是多个目标缺值时如何按条件分配，不能用它改写本条的有效值复用规则。

参与功能按 TS 24.229 和 RFC 3428 生成这条 MESSAGE，按 TS 24.229 发出，并须为 B 保存位置上报配置。第 9、10 步列的是发送和保存，没有写须等设备回 200 OK、确认应用或实际开始上报才存。发送或保存不证明 B 已收到或使用配置。

本条的注说，参与功能可以先找出激活了某功能别名的用户，并指向 §9A.2.2.2.8 获取某一 MCPTT ID 的别名激活情况；不因此要求发配置前先查别名或在请求里加别名。若处理的是 [LMS 的 HTTP 配置通知](lms-registration-configuration.md)，按该接口自己的版本和收件条件查。

依据：[TS 24.379 V19.4.0 §13.2.2 开头、第 1–9 步，印刷页 572](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=573)；[第 10 步和注，印刷页 573](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=574)。
