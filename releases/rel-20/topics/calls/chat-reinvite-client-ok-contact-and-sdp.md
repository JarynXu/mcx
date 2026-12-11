# 受限聊天组呼中，客户端怎样用 200 OK 回应 re-INVITE？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.2。MCPTT 客户端在受限聊天组呼中收到 SIP re-INVITE；本条适用于按需会话和预建立会话。

**接受请求是必做，检查资源优先级是可选。** 客户端须按 TS 24.229 接受 re-INVITE，生成 SIP 200 (OK)。它可以检查请求是否带 `Resource-Priority`；如果带了，也可以据此采取进一步动作。步骤 5 引用 TS 24.229，这些后续动作不在 TS 24.379 的规定范围内。

**响应的 Contact 须带两个媒体特性标签**：`g.3gpp.mcptt` 和 `g.3gpp.icsi-ref`。后者须含值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`（步骤 6–8）。

**两种会话都须在 200 中回答来件的 SDP offer。** 区别在于怎样生成 SDP answer：

- **按需会话**：遵循 TS 24.229 和本规范 §6.2.2 的补充规定（步骤 9）。
- **预建立会话**：遵循 TS 24.229，以这个预建立会话已协商的参数为依据（步骤 10）。注释点名两个媒体级段：MCPTT 语音媒体流的段、媒体话权控制实体的段。预期这两段各自与原先协商的对应段相同；注释没有要求整份 SDP 原样复制。

客户端须按 TS 24.229 将该 200 发往 MCPTT 服务器（步骤 11）。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.2 步骤 5–11 及步骤 10 后的注释。

相关：[预安排组呼的 re-INVITE 是另一条流程](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)；[客户端发出聊天组呼初始 INVITE 后如何处理应答](chat-invite-responses-and-session-info.md)。
