# 被叫侧参与功能怎样处理紧急或紧迫危险组呼的 re-INVITE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.6 的请求段。参与 MCPTT 功能（PF）收到发往 MCPTT 组中被叫客户端的 SIP re-INVITE，请求含紧急（emergency）或紧迫危险（imminent peril）指示。

## 从 MCPTT 业务正文识别两种指示

要判断本节所指的紧急或紧迫危险指示。

在 `application/vnd.3gpp.mcptt-info+xml` 正文中，紧急指示对应 `<emergency-ind>`，紧迫危险指示对应 `<imminentperil-ind>`。流程入口要求来件含其中一种指示；本段未写元素值须为 `true`。这两处定义原文写的是 incoming SIP INVITE，随后流程入口写的是 SIP re-INVITE。（§10.1.1.3.6；段首定义 1)、2)；其后 re-INVITE 收件条件）

## 必须检查有没有 Resource-Priority；对已有字段采取进一步动作是可选项

PF 收到上述 re-INVITE。

PF 须检查来件是否含 `Resource-Priority` 头字段。步骤 1) 在此处原文写的是 incoming SIP INVITE。若含该字段，PF 可以依 TS 24.229 [4] 作进一步处理；这些动作不在本规范范围内。后续生成和发送步骤没有把该头存在列为条件。（§10.1.1.3.6；请求处理步骤 1)，对照步骤 2) 至 4)）

## 生成新的 re-INVITE，以本次收到的 offer 为依据

PF 为被叫客户端构造出站请求。

PF 须按 §6.3.2.2.10 生成出站 SIP re-INVITE，并按 §6.3.2.2.1 在其中加入 SDP offer。依据是本次收到的 re-INVITE 中的 SDP offer；“基于”不等于逐字照抄。（§10.1.1.3.6；请求处理步骤 2)、3)）

## 朝被叫客户端发送 re-INVITE

出站 re-INVITE 已生成并带有上述 SDP offer。

PF 须按 TS 24.229 [4] 朝该 MCPTT 客户端发送 SIP re-INVITE。这里指明的是请求方向，没有指定 PF 与客户端之间的下一跳。（§10.1.1.3.6；请求处理步骤 4)）

## 适用边界

这里只说明被叫侧 PF 的请求处理。条文未指定新的优先级值、鉴权流程或下一跳地址；发出请求不代表客户端已接受。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照始发侧 PF：何时使用来件的 offer，何时改用预建立会话先前协商的 SDP。](forward-client-reinvite-with-session-specific-sdp-at-participating-function.md)
- [沿请求继续到被叫客户端：客户端收到预安排组呼的优先级 re-INVITE 后如何处理。](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)
- [若要重入已有组呼，查参与功能怎样映射会话标识](map-rejoin-invite-target-from-incoming-invite-or-refer-at-participating-function.md)
- [查客户端返回 200 以后，上游应答怎样生成](return-client-priority-reinvite-ok-at-terminating-participating-function.md)
