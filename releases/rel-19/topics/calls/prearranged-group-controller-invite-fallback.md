# 预安排组呼：控制功能如何寻址，收到 403 后何时改邀成员？

**发 INVITE 时用 Request-URI 找伙伴系统的服务，用正文指定伙伴组。** 控制功能收到这笔 INVITE 的 403，只有本地策略允许，且响应同时带 **Warning 128、名单头、名单正文**，才走本条的改邀成员程序。

## 发给伙伴系统：四个位置各填什么？

这里的发送方是控制 MCPTT 功能。先以伙伴系统拥有的目标组为准，找为这个组 ID 服务的非控制 MCPTT 功能。

| 消息位置 | §10.1.1.4.1.2 的取值 |
| --- | --- |
| SIP Request-URI | 为**伙伴系统拥有的目标组**服务的非控制功能的公共服务标识（PSI）。 |
| `P-Asserted-Identity` | 发送方控制功能自己的 PSI。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-request-uri>` | 由伙伴非控制功能承载的 MCPTT 组 ID。 |
| 同一正文的 `<mcptt-calling-group-id>` | 由发送方控制功能服务的组 ID。 |

若双方在不同信任域，Request-URI 中的 PSI **可以**标识伙伴系统的入口网关；主系统也**可以**经自己的出口网关转发。这是两个位置。NOTE 3、4 没有规定如何发现伙伴 PSI，或如何经本方出口网关转发。

控制功能按 §6.3.3.1.2 生成 INVITE，将 `Recv-Info` 设为 `g.3gpp.mcptt-floor-request`。按 §6.3.3.1.1，以收到的来自发起网络的 INVITE 中的 SDP offer 为依据生成出站 offer，再按所引 TS 24.229 将请求发往伙伴系统。

## 收到这笔 INVITE 的 403：何时改邀，邀多少？

| 检查项 | 触发条件 |
| --- | --- |
| 本地策略 | 允许走此分支。 |
| `Warning` | 包含 MCPTT 告警码 `128`。 |
| `P-Refused-URI-List` | 这份 403 带名单首部。 |
| `application/resource-lists+xml` | 这份 403 同时带此类型的 MIME 正文；仅有首部不够。 |

条件齐全后，控制功能须先检查**组的成员数**是否超过组文档中的 `<on-network-max-participant-count>`。超过时，须从名单正文中只邀请该上限数量的成员；具体邀请谁由运营商策略决定。控制功能须按本条使用 URI-List 中的 MCPTT ID 邀请用户。NOTE 5 说明，正文中的这些 ID 标识用查询法重组时需要邀请的伙伴系统用户。这里比较的是组成员数，不是名单条目数。本条没有给出名单去重、名单不足时补人或选人排序的算法。

**两端分别核。** [非控制侧构造 403 的规则](prearranged-group-trusted-refusal.md)另有适用条件：伙伴侧尚无进行中的预安排组呼。该条第 4 步和第 5 步取成员失败的分支明文加 Warning 128；第 5 步取到成员的分支明文加名单头。只核对接收端走了哪条回包分支，不能判定控制侧实收的同一份 403 已满足上表，更不能判定本地策略允许。也不能据此断言两端无法互通。

**原文：**3GPP TS 24.379 V19.4.0（Stage 3），[§10.1.1.4.1.2 寻址与 403 分支，印刷页 292](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=293)；[§10.1.1.5.2.2 第 4、5 步，页 311](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=312)。本页不展开所引 RFC 5318、TS 23.379 或 TS 24.481。伙伴侧[已有预安排组呼](ongoing-group-controller-invite.md)，或新呼叫继续走到[上行 183/200](prearranged-group-upstream-response.md)，各查对应分支。

若伙伴回的是 200 而非 403，见[控制侧收到伙伴 200 后的媒体、订阅与等待条件](partner-group-invite-ok-and-floor-info.md)。
