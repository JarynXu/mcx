# 组呼优先状态重邀：被叫客户端回 200 后，被叫侧参与功能直接转发吗？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.6。被叫侧参与 MCPTT 功能（PF）收到面向组内被叫客户端、带紧急或紧迫险情指示的 re-INVITE，已向该客户端发送出站 re-INVITE。这里从客户端对这次重邀回 200 讲起。

## 收到的是客户端的 200，发出的是参与功能生成的 200

被叫侧 PF 收到 SIP 200 (OK)，该响应对应它刚发往被叫 MCPTT 客户端的 re-INVITE。

PF 须按 §6.3.2.2.4.2 生成 SIP 200 (OK)。客户端的响应触发这一步；不能把随后的“转发”理解成原封不动转发客户端的整份响应。（§10.1.1.3.6；响应段引导句、步骤 1)；对照请求段步骤 4)）

## 出站 200 的 SDP answer 以入站 200 的 answer 为依据

被叫侧 PF 正在构造上述 SIP 200 (OK)。

PF 须按 §6.3.2.2.2.1，在出站 200 中携带 SDP answer，其依据是收到的客户端 200 中的 SDP answer。本段要求“以它为依据”，没有要求两份 SDP 逐字相同。（§10.1.1.3.6；响应段步骤 2)）

## 先与媒体面交互，再转发 200

被叫侧 PF 已生成 200，并放入所需的 SDP answer。

PF 须按 TS 24.380 与媒体面交互，再按 TS 24.229 转发 SIP 200 (OK)。与媒体面交互是流程中的一个动作，不是媒体已接通的证明。（§10.1.1.3.6；响应段步骤 3)、4)）

## 适用边界

本段的触发条件明确写 200 (OK)，不是任意 2xx；它没有规定其他响应怎么处理，也没有指名转发这份 200 的下一跳。不要把始发侧参与功能或控制功能的流程套过来。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [若要查预安排组呼的被叫客户端如何处理优先状态重邀，读客户端流程。](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)
- [若 re-INVITE 来自始发侧服务的客户端，读始发侧参与功能的响应分支。](return-success-or-forbidden-for-served-client-group-reinvite-at-pf.md)
- [若收到的是拆话 BYE，查被叫参与功能的拆话流程](handle-group-bye-at-terminating-participating-function.md)
- [回看送往客户端的优先重邀从何而来](forward-emergency-or-imminent-peril-reinvite-at-terminating-participating-function.md)
