# 紧迫险情组呼的重邀走到应答时，控制功能要在 200 OK 里放什么？

控制 MCPTT 功能处理聊天组呼的紧迫险情 re-INVITE，若流程走到 §10.1.2.4.1.3 步骤 5–9，返回的是这条 **re-INVITE 的 SIP 200 (OK)**。

**SDP answer 要看前面做过什么。** 通常须在 200 里带上 SDP answer，按 TS 24.229 和 §6.3.3.2.1 的补充规定填写。如果在本节步骤 2 或步骤 4 已执行 §6.3.3.1.8 的流程，步骤 5 不再要求携带 answer。这里没有说此时禁止携带 answer。

**Supported 要带两个选项标签。** 步骤 6 要求带 `norefersub`（RFC 4488），步骤 7 要求带 `tdialog`（RFC 4538）。二者都是 `Supported` 头字段的内容。前面针对 SDP answer 的例外不取消这两个要求。

控制功能随后须按 TS 24.380 与媒体面交互，再按 TS 24.229 把 200 (OK) 发往 MCPTT 客户端。本节到发送响应为止，没有给出随后处理 ACK 的规则。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.3 步骤 5–9。若要查何时转入本节，见[控制功能收到聊天组呼重邀时的分流条件](chat-control-reinvite-priority-check-and-peril-diversion.md)。
