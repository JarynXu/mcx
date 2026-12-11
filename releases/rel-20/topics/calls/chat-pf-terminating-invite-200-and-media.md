# 聊天组呼：被邀客户端回 200 OK 后，终止侧参与功能怎么处理？

终止侧参与 MCPTT 功能已[向被邀客户端发出 SIP INVITE](chat-pf-terminating-invite-addresses-and-offer.md)。它收到对此 INVITE 的 **SIP 200 (OK)** 后，须先生成自己的 200，再按规定转发。四步的执行者都是参与功能：

1. 按 §6.3.2.2.4.2 生成 SIP 200 (OK)。
2. 在新生成的 200 中带上 SDP answer。以客户端返回的 200 中的 SDP answer 为依据，按 §6.3.2.2.2.1 填写。
3. 按 3GPP TS 24.380 与媒体平面交互。
4. 按 3GPP TS 24.229 转发 SIP 200 (OK)。

这里的触发条件是客户端返回 **200 (OK)**。本段没有把四步推广到所有 2xx，也没有列出具体的媒体平面操作。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.1.3，收到 200 (OK) 段步骤 1–4。
