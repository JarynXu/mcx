# MCPTT 位置上报：参与功能和客户端各做什么，位置用在哪里？

**参与 MCPTT 功能（PF）配置上报规则，可以向客户端索要位置，并接收 UE 的位置报告。MCPTT 客户端负责上报。** 位置信息还供 PF 判断是否使用 MBMS 承载；LTE MBMS 与 5G MBS 共存时，其中的跨接入制式信息还用于判断切换后怎样接收 MCPTT 业务。

## 谁提出要求，谁发报告？

| 要查什么 | 角色与方向 | 去哪查细节 |
| --- | --- | --- |
| 配置上报 | PF 给终端配置位置上报。 | [配置何时下发，客户端收到后做什么](mcptt-location-configuration-trigger-and-reception.md) |
| 明确索要位置 | PF 可以明确要求客户端上报该 UE 自身的位置。 | [这条请求的 SIP MESSAGE 怎样构造](mcptt-location-request-to-client.md) |
| 发送、接收报告 | 客户端按收到的配置上报，也会在收到明确请求时上报；PF 接收来自 UE 的报告。 | [客户端两种上报入口](mcptt-target-location-request-and-report-trigger.md)、[参与功能怎样处理收到的报告](mcptt-report-reception.md) |

明确索要不是要求客户端等配置中的某个事件再上报。具体收件条件、计时器和发出的报文要按各自程序查。如果记录里是 LMC 把位置提交给 LMS，则看[单独的 HTTP 发布程序](lms-location-report-publish.md)。

## 位置怎样影响承载？

- **是否使用 MBMS。** PF 用位置信息判断是否使用 MBMS 承载，§13.1 把具体承载程序指到 §14。要查可用承载公告和监听反馈，看[MCPTT MBMS 承载程序](../calls/mbms-announcement-listening-feedback.md)。
- **跨接入制式改变后怎样接收。** LTE MBMS 和 5G MBS 共存时，PF 使用位置信息中的跨接入制式（inter-RAT）信息，判断发生跨 RAT 变化后怎样接收 MCPTT 业务。要解释报告里的 `InterRatType` 值，看[报告的切换方向字段](mcptt-sip-report-measurement-context.md)。

这两段说明 PF 用哪些信息作判断。单凭位置报告，不能断定已选择某个承载或终端已收到业务；§13.1 也没有给出哪种变化必选组播或单播的策略。

依据：[3GPP TS 24.379 V19.4.0 §13.1 第 2–5 段和 §13.2.1，印刷页 572](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=573)。
