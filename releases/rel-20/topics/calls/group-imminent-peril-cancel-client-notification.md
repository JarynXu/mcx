# 收到组紧迫险情撤销通知后，终端回了 200，就表示组状态已改吗？

不一定。终止侧 MCPTT 客户端收到这类 SIP MESSAGE 通知，须回送 **SIP 200 (OK)**。但本节要求它改组状态，还要看通知正文。

- **看正文。** 如果通知含 `application/vnd.3gpp.mcptt-info+xml` 正文，且其中的 `<imminentperil-ind>` 为 `false`，客户端须把该组的紧迫险情状态设为 `MIG 1: no-imminent-peril`。同一条件下，客户端**宜**提示用户该组的紧迫险情已撤销，并显示正文里的组标识 `<mcptt-calling-group-id>` 和用户标识 `<mcptt-calling-user-id>`。改状态是必须的，显示提示是建议。
- **看响应。** 客户端须按 TS 24.229 生成 200，并向**参与 MCPTT 功能**发送。这两步不在上述 `false` 条件内。因此，只看到 200，不能断定用户看到了提示或终端已设为 MIG 1。这里说的是已识别的撤销通知，不是任意 MESSAGE。

撤销的是**组状态 MIG**，不是结束组呼；本节没有设置组呼状态 MIGC 的步骤。若看的是[用户发起的取消请求](group-imminent-peril-cancel-client-request.md)，应查[发起端如何按响应更新状态](group-imminent-peril-cancel-client-state.md)；若发起取消时预安排组呼仍在进行，应查[re-INVITE 的 MIG、MIGC 规则](cancel-in-progress-imminent-peril-at-prearranged-group-client.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.6.2.2：步骤 1)a)i)–ii) 规定提示内容，1)b) 规定组状态，2)–3) 规定生成和回送 200。
