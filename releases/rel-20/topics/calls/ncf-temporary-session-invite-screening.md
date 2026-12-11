# 临时组会话由哪一侧送来 INVITE，非控制功能何时回 500、488 或 403？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.5.5：预安排组会话尚未进行，组的非控制 MCPTT 功能（NCF）收到参与 MCPTT 功能发给它的 SIP INVITE。

本节的入口是**参与功能 → 组的非控制功能**。注 1 将它与另一种发给非控制功能的 INVITE 作比较：来自**控制功能**的那一种在 `Contact` 头中带有 `isfocus` 标签。下面检查业务标签时，读的是另一个头 `Accept-Contact`。

| NCF 检查什么 | 对这条来向 INVITE 的处理 |
|---|---|
| 资源不足而无法处理请求，或存在拥塞风险 | **可以回 500**（Server Internal Error）。若选择拒绝，NCF 还可以按 RFC 3261 带 `Retry-After`；它并非每个 500 的必填头。未在这一步拒绝，就继续检查。（步骤 1） |
| 媒体参数是否可接受、SDP offer 是否提供 MCPTT 语音编解码器 | 任一条件不满足，**须回 488**（Not Acceptable Here）；两项均满足才继续。（步骤 2） |
| `Accept-Contact` 是否含 `g.3gpp.mcptt`，并含取值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` | 任一要求不满足，**须回 403**（Forbidden），不再执行剩余步骤。（步骤 3a、3b） |

## 适用边界

注 1 没有给出凭 isfocus 单独判断所有 INVITE 来源的通则，也没有为这个标签单列拒绝码。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.5 引导段、注 1 及步骤 1)–3)。

相关：[接收检查通过后，用哪个字段取组文档？](ncf-temporary-session-group-document-and-priority.md)；[对照来自控制功能的邀请及其接收检查](ncf-new-call-invite-screening.md)。
