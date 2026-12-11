# 已归属但尚未加入聊天组的客户端，如何接受紧急或紧迫险情组呼的初始 INVITE？

MCPTT 客户端已归属该聊天组，但尚未加入。收到紧急或紧迫险情组呼的初始 SIP INVITE 后，如果没有按[步骤 1、2 的拒绝流程](chat-incoming-priority-invite-eligibility-and-rejection.md)结束处理，客户端须按 TS 24.229 接受请求并生成 200 (OK)。它须检查来件是否带 `Resource-Priority`；若带有该字段，是否据此采取进一步动作是可选的。步骤 5 引用 TS 24.229，TS 24.379 不规定这些后续动作。

**200 (OK) 须带以下内容：**

| 位置 | 客户端怎样填写 |
|---|---|
| `Require` | 包含 `timer` 选项标签。 |
| `Contact` | 同时带 `g.3gpp.mcptt` 和 `g.3gpp.icsi-ref` 两个媒体特性标签，后者含值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。 |
| `Session-Expires` | 须带此头，并按 RFC 4028 启动 SIP 会话定时器。来件没有 `refresher` 参数时，把响应中的 `refresher` 设为 `uas`；来件有此参数时，沿用来件 `Session-Expires` 中的值。 |
| SDP | 针对来件的 SDP offer 给出 SDP answer，按 TS 24.229 并遵循本规范 §6.2.2 的补充规定。 |

客户端须按 TS 24.229 将 200 (OK) 发往 MCPTT 服务器，再按 TS 24.380 与媒体面交互。**可选的功能别名显示查的是来件。** 如果 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文在 `<mcpttinfo>` → `<mcptt-Params>` → `<anyExt>` 下含 `<functional-alias-URI>`，客户端可向本机用户显示**邀请方 MCPTT 用户**的功能别名。

这是接受初始 INVITE 的路径。前面的[紧急或紧迫险情提示及状态更新](chat-initial-invite-priority-display-and-states.md)使用不同字段；若来件是同一组呼内的 re-INVITE，见[重邀的 200 OK 流程](chat-reinvite-client-ok-contact-and-sdp.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.1.6 步骤 5)–14)。
