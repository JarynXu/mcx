# MCPTT 终端发位置报告：何时随其他 SIP 请求发送，何时单独发 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.3.4.2。MCPTT 客户端已要发送位置报告。先看它是否还要为别的事情发 SIP 请求，再决定用哪条消息携带报告。

## 有别的 SIP 请求要发，就把报告放在那条请求里

客户端要发送位置报告，同时判断是否有其他原因需要发送 SIP 请求。

有，就在那条请求中加入位置报告；§14 的 MBMS 监听报告 MESSAGE 是例子，不是唯一可用的请求。没有，就须按 TS 24.229 与 RFC 3428 新建一条 SIP MESSAGE 发送位置报告。两条分支的区别是有无其他待发请求，不是这份位置报告由谁触发。（§13.3.4.2；第一段及步骤 1)：随其他请求带报告；第二段起句：无其他请求时新建 MESSAGE）

## 两条分支都写报告；按请求上报时才有这里的编号回填要求

在随其他请求发送或单发的分支，客户端构造位置正文。

须加入 `application/vnd.3gpp.mcptt-location-info+xml` 正文，在根元素 `<location-info>` 内带 `<Report>`。若报告由位置请求触发，`ReportID` 属性须填收到的那个请求的 `RequestID`。正文还须带已触发条件对应的上报元素，并用 `<TriggerId>` 子元素携带这些条件关联的 `Trigger-Id` 值。两支的小项 b) 对子元素分别用复数、单数，后者也写到每个已触发条件的值。（§13.3.4.2；随其他请求的 1)(a)–(c)；单发 MESSAGE 的 3)(a)–(c)）

## 单发 MESSAGE：地址取配置消息的 P-Asserted-Identity

没有其他原因要发送 SIP 请求，客户端为位置报告新建 MESSAGE。

`Request-URI` 须填先前收到的**位置上报配置 MESSAGE** 中 `P-Asserted-Identity` 的 SIP URI。即使是一次位置请求触发报告，本步也不是让客户端从那次查询取投递地址。`Content-Type` 为 `application/vnd.3gpp.mcptt-location-info+xml`；`Accept-Contact` 带 `g.3gpp.mcptt` 及 `require`、`explicit` 两个参数（RFC 3841）。（§13.3.4.2；单发 MESSAGE 的 1)、2)、4)：配置消息的 P-Asserted-Identity、Content-Type、Accept-Contact）

## 两条分支都启动计时器，并重置所有触发条件

客户端已按所选分支构造报告正文。

客户端须将 `minimumReportInterval` 计时器设为 `minimumReportInterval` 时长并启动，然后重置所有触发条件，不只是本次触发的那几个。单发分支在这些步骤之后，明确要求按 TS 24.229 发送新建的 SIP MESSAGE；随其他请求的分支没有另建和另发这条 MESSAGE 的步骤。（§13.3.4.2；随其他请求的 2)、3)：设定并启动计时器、重置所有触发；单发的 5)–7)：计时、重置、发送）

## 适用边界

本条规定报告的发送步骤，不规定什么位置事件触发上报。出站地址取自哪条消息，与报告编号取自哪条消息，是两个问题。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查 PF 下发配置时，P-Asserted-Identity 中写的是谁](mcptt-location-reporting-configuration-to-client.md)
- [查目标终端怎样识别一次位置请求，以及发报告与重置计时器的顺序](mcptt-target-client-receives-location-information-request.md)
- [查触发、定时器与按需请求何时进入发送流程](mcptt-client-decides-when-to-send-location-report.md)
- [查 PF 收到终端报告后怎样检查并处理](participating-function-receives-mcptt-client-location-report.md)
