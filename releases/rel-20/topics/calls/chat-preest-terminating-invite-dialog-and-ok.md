# 聊天组呼使用被叫的预建立会话时，收到 INVITE 或 re-INVITE 后怎样通知客户端？

无论收到的是 INVITE 还是 re-INVITE，被叫侧参与 MCPTT 功能都须按 §6.3.2.2.10 **生成一条新的 re-INVITE，在现有预建立会话的对话内发给被叫客户端**。即使收到的是初始 INVITE，也不把它原样发给客户端。发送遵循 TS 24.229。

这条出站 re-INVITE 的内容取决于来件：

- **Resource-Priority：**入站 INVITE 或 re-INVITE 带此头时，出站请求也须带上，内容与收到的一致。
- **SDP offer：**须按 §6.3.2.1.1.2 以收到的 offer 为依据生成出站 offer。注 2 所说的“一致”有具体对象：按照 §10.1.2.3.1.3 的复用条件，MCPTT 话音流和媒体话权控制实体这两个媒体级描述，预期各自与预建立会话中已有的对应描述相同。不是说整份 SDP 必须逐字复制。

注 1 单独说明了入站 **INVITE** 带 `<MKFC-GKTPs>` 的情形：参与功能实际上忽略这个元素，不转发它，因此被叫客户端使用单播媒体传输。注中没有把这个说明扩展到入站 re-INVITE 或整个组。

**客户端对上述 re-INVITE 返回 200 (OK)** 时，参与功能须按 §6.3.2.2.4.2 生成 200 (OK)，按 §6.3.2.2.2.2 在其中填写 SDP answer，再按 TS 24.229 发送。这里规定的是该请求的 200；本节没有给出其他成功码或失败响应的处理。

要判断什么时候转入本流程，可分别看[初始 INVITE 的预建立会话复用条件](chat-pf-terminating-invite-admission-and-session-reuse.md)与[入站 re-INVITE 的对话选择](chat-terminating-pf-reinvite-and-ok.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.2.2，请求段步骤 1)–4)、注 1–2 及响应段步骤 1)–3)。
