# 聊天组呼撤销紧迫险情时，客户端怎样判断权限，组标识和发起人标识由谁填写？

Rel‑20，TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.5。MCPTT 用户要求撤销聊天组正在进行的紧迫险情时，客户端须按 TS 24.229 及本条补充规定生成 SIP re-INVITE。按需会话和预建立会话均适用。

**先判定撤销权限。** 若按 §6.2.8.1.10 判定用户无权撤销本组的紧迫险情状态，客户端宜提示用户没有权限，且必须跳过本条其余步骤。因此即使前文提到生成 re-INVITE，也不能继续走到发送步骤（步骤 1）。

有权继续时，客户端须在请求中携带 `application/vnd.3gpp.mcptt-info+xml` 正文，按 §6.2.8.1.11 填写（步骤 2）。步骤 4 又区分两个标识：

- **客户端填组标识。** 在 `<mcpttinfo>` 下的 `<mcptt-Params>` 中，将 `<session-type>` 设为 `chat`，将 `<mcptt-request-uri>` 设为组标识。这里写的是 XML 元素，不是 SIP 请求行的 Request-URI。
- **发起侧参与 MCPTT 功能填发起人标识。** 注 1 说明，客户端的这份正文不带发起用户的 MCPTT ID；发起侧参与 MCPTT 功能在它发出的 re-INVITE 正文中插入该 ID。不能把客户端正文里没看到这个 ID 当作后续请求也应省略它。

下一步见[撤销请求的优先级、Contact、SDP 和发送](chat-imminent-peril-cancel-priority-contact-and-sdp.md)。[收到对端撤销指示时的状态处理](chat-reinvite-imminent-peril-cancellation.md)属于接收端的另一条流程。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.5 条首、步骤 1、2、4 及注 1。
