# 私呼中的 re-INVITE 怎么回 200？预建立会话的 SDP 和转接对话标识从哪里取？

在已经建立的在网带话权私呼中，收到 SIP re-INVITE 的 MCPTT 客户端须接受请求，按 TS 24.229 生成 `200 (OK)`，向 MCPTT 服务器发送。这里不尝试改变现有应答模式。两种会话都把 **SDP answer 放进 200**，区别在于答复中的参数按什么依据确定：

| re-INVITE 所在会话 | 客户端如何回答这次 offer |
| --- | --- |
| 按需会话 | 按 TS 24.229 回答收到的 SDP offer，并采用 TS 24.379 §6.2.2 的补充规定。 |
| 预建立会话 | 按 TS 24.229 回答收到的 SDP offer，以该预建立会话已经协商的参数为基础。注 2 说，MCPTT 语音流和媒体话权控制实体各自的媒体段预期与先前协商的一致；不是要求整个 SDP 逐字复制。 |

**如果是已宣告的转接：** 请求中的 `mcptt-info` 消息体（`application/vnd.3gpp.mcptt-info+xml`）在 `mcpttinfo/mcptt-Params/anyExt` 下带有 `transfer-announced-ind=true` 时，客户端须设置同一路径下的 `replaces-header-value`。它表示一个 SIP 对话：**Call-ID 和 From-tag 取自收到的请求；To-tag 取自本客户端发出的 200。** 填的是 XML 元素，不是要求新增一个 SIP `Replaces` 头。

客户端可检查收到的请求是否携带 `Resource-Priority` 头；若有，可按 TS 24.229 作进一步处理。它不是本条规定的接受前提。发出 200 后，客户端还须按 TS 24.380 与媒体面交互；仅见 200，不能判断语音已经切换或话权已经授予。

紧急升降级另见[接收方怎样改优先级与本机告警](private-call-terminating-reinvite-emergency-states.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.3 步骤 3、5、5A、6–9 及注 1、2。此处不展开 TS 24.229、TS 24.380 的内部流程。
