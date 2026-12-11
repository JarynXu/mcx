# 聊天组呼邀请组成组后，控制功能收到 200 要做什么？收到话权请求 INFO 又怎么回？

这里有两条方向相反的 200：**先看控制 MCPTT 功能收到的 INVITE 应答，再看它发给非控制 MCPTT 功能的 INFO 应答。**

**组成组的非控制功能对 [INVITE](chat-control-invite-to-constituent-ncf.md) 回了 200 (OK)。** 控制功能须按 TS 24.380 §6.3 与媒体面交互。另有两件事各看一个条件：

- 至少一个 MCPTT 客户端已订阅会议包时，控制功能须按 §10.1.3.4.3 向非控制功能订阅会议事件包。这里没有要求那个客户端必须属于这次受邀的组。
- 如果这条 200 包含 `<floor-state>`，值为 `floor-taken`，控制功能须等待非控制功能发来带话权请求的 SIP INFO。是否等待取决于响应中的话权状态，与是否有客户端订阅无关。

**控制功能实际收到带话权请求的 INFO。** 须看两个标识是否都对得上：`Request-URI` 含有 MCPTT 会话 ID，标识一条**正在进行的临时组会话**；`application/vnd.3gpp.mcptt-info+xml` 正文里的 `<mcptt-calling-group-id>` 是**受邀加入该会话的组**的 MCPTT 组 ID。两项均满足，控制功能须按 TS 24.229 向非控制功能回 **这条 INFO 的 200 (OK)**，并按 TS 24.380 §6.3 与媒体面交互。这个 200 本身不表示已授予话权。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.1A，INVITE 的 200 响应段步骤 1–3；INFO 段条件 1–2、动作 1–2。若查预安排组呼而非聊天组呼，见[预安排组呼的伙伴组响应](handle-partner-group-invite-response-and-floor-info-at-controlling-function.md)。
