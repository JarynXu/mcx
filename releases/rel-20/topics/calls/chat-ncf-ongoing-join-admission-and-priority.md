# 聊天组呼已在进行，非控制功能何时回 488 或 403，通过检查后怎样处理优先级？

MCPTT 组的非控制功能（NCF）收到发给本组 NCF 的 SIP INVITE，且聊天组呼已经在进行。**媒体条件不满足回 488；业务标签不全、组成组处于指定紧急状态、伙伴系统与主系统没有互助关系，分别是三种 403。** 要分清后两种，看 Warning 文本和触发条件。

| 步骤 | NCF 检查什么 | 不满足准入条件时 |
|---|---|---|
| 1 | 媒体参数可接受，且 SDP offer 提供 MCPTT 语音编解码器 | 任一项不满足，回 488 (Not Acceptable Here)；两项都满足才继续。 |
| 2 | 在 `Accept-Contact` 中检查 `g.3gpp.mcptt`，以及带有指定值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` | 缺任一项，回 403 (Forbidden)，不再处理后续步骤。步骤 2 未为这项拒绝指定下列 Warning 文本。 |
| 2A | MCPTT 紧急组呼状态是否为 `MEGC 2: emergency-call-requested` 或 `MEGC 3: emergency-call-granted` | 命中任一状态，回 403，按 §4.4 把 Warning 文本设为 `166 constituent group is in an emergency call state`，停止处理。 |
| 3 | 伙伴 MCPTT 系统与来件 `P-Asserted-Identity` 所标识的主 MCPTT 系统是否有互助关系 | 没有互助关系，回 403，按 §4.4 把 Warning 文本设为 `128 isfocus already assigned`，停止处理。 |

来件的 `Contact` 带有 `isfocus`（注 1）。它不是步骤 2 要查的 `Accept-Contact` 标签。步骤 3 的触发条件是**没有互助关系**，不是检测到第二个 focus。

注 2 提到，TS 23.280 的系统流程考虑了本地策略允许紧急状态下的组成组参加重组的可能性。但本版 TS 24.379 不支持把该组成组的紧急状态转移给重组后的组。这条说明没有给步骤 2A 的 403 增加例外。

通过上述检查后，步骤 4 要求 NCF 缓存 INVITE 的内容，条件是该内容在 `Contact` 头中收到，且相应的特征标签受支持。这里没有要求无条件缓存整条 INVITE。步骤 5 要求检查入站 INVITE 是否带 `Resource-Priority`；按 TS 24.229 对请求给予优先处理是可选的，并非见到该头就必须优待。

本流程接下来查：[通过准入后的 200、ACK 和模式切换](chat-ncf-ongoing-invite-200-and-ack.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.3 接收条件、注 1–2、步骤 1、2、2A、3–5。若呼叫类型是预安排组呼而不是聊天组呼，见[进行中的预安排组呼：NCF 的准入检查](ncf-ongoing-join-admission.md)。
