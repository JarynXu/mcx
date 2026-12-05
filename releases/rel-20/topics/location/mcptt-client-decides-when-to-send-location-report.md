# MCPTT 终端什么时候报位置：触发规则要看计时器，显式请求走另一条路

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.3.1 与 §13.3.4.1。主体是 MCPTT 客户端。两种事件会让它上报位置：已有的上报条件满足，或参与 MCPTT 功能（PF）显式请求一份报告。

## 规则触发：先查计时器，到期时看是否还有任一条件成立

某个位置上报触发条件满足。

客户端检查 minimumReportInterval 计时器。如果它正在运行，就等它到期。到期时，只要仍有任一上报触发条件为真，客户端就须按 §13.3.4.2 发送位置报告。检查对象是所有上报触发条件，并非只看最初触发的那一项；条件曾经为真，也不等于到期时一定要发。（§13.3.4.1；首段：检查运行状态及等待到期；步骤 1：any of the reporting triggers are still true）

## PF 显式请求：按请求发送报告，不等规则再次触发

客户端收到 §13.3.3 所述的位置请求。

客户端须按 §13.3.4.2 发送位置报告。这是与规则触发并列的分支；条文没有把“计时器到期且仍有触发条件成立”列为响应这个请求的前提。（§13.3.1、§13.3.4.1；§13.3.1 首段：规则满足或收到 PF 请求、§13.3.4.1 末段：收到位置请求后发送报告）

## 发报告不一定要单独起一条 MESSAGE

客户端要发送位置报告。

客户端可以利用它因其他原因本来就要发的一条合适的 SIP 消息携带报告，也可以把报告放在 SIP MESSAGE 请求中。这里的 SIP 消息是泛称，MESSAGE 则是具体的 SIP 方法。（§13.3.1；首段第 2 句：合适的现有 SIP 消息或 SIP MESSAGE 请求）

## 用 MESSAGE 上报：位置正文按配置填，接入网头字段只作补充

客户端用 SIP MESSAGE 请求上报位置。

MESSAGE 包含 §F.3 规定的 `application/vnd.3gpp.mcptt-location-info+xml` MIME 正文，客户端按自己的上报配置填写其中的元素。`P-Access-Network-Info` 头字段可以再携带位置信息，是可选补充，不能代替该正文。（§13.3.1；第二段：F.3 MIME 正文、按配置填写、可附加的 P-Access-Network-Info）

## 适用边界

§13.3.4.1 写明运行中的计时器怎么处理，没有为“触发时计时器未运行”另写分支，也没有给出固定等待时长。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查目标终端如何识别显式请求，以及报告与重置计时器的先后](mcptt-target-client-receives-location-information-request.md)
- [查收到位置配置时，客户端如何设置触发条件并启动计时器](mcptt-client-receive-or-request-reporting-configuration.md)
- [查决定上报后如何选择 SIP 请求和填写字段](send-mcptt-location-report-on-another-request-or-standalone.md)
