# 被叫侧参与功能收到没有 Answer-Mode 的 INVITE：如何选自动或手动接通流程？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.2。对象是被叫侧参与 MCPTT 功能（T-PF）。它收到供其处理的组呼 SIP INVITE，前序检查未终止流程。按需会话和预建立会话均适用。

## MKFC-GKTPs 不向被叫转发；单播结论限于这个被叫客户端

T-PF 在收到的 SIP INVITE 中发现 `<MKFC-GKTPs>`。

步骤 6) 为 void，没有待执行的动作。紧接的注 2 说明：T-PF 忽略该元素，不转发；因此对这个被叫客户端使用单播媒体传输。注释不是对整组媒体传输方式的要求。（§10.1.1.3.2；步骤 6)、注 2）

## 没有 Answer-Mode，且被叫先前指示 auto-answer：走自动流程

来件无 Answer-Mode 头，且 T-PF 按 §7.3.3 或 §7.3.4 从受邀 MCPTT 客户端收到的 `application/poc-settings+xml` 正文里，Answer-Mode Indication 为 `auto-answer`。

这两个条件同时成立时，T-PF 须按 §6.3.2.2.5.1 和 RFC 5373 执行自动接通流程。单凭 INVITE 没带该头，不能选自动接通。（§10.1.1.3.2；步骤 7)）

## 没有 Answer-Mode，且被叫先前指示 manual-answer：走手动流程

来件无 Answer-Mode 头，且 T-PF 按 §7.3.3 或 §7.3.4 从受邀 MCPTT 客户端收到的 `application/poc-settings+xml` 正文里，Answer-Mode Indication 为 `manual-answer`。

这两个条件同时成立时，T-PF 须按 §6.3.2.2.6.1 和 RFC 5373 执行手动接通流程。没有收到被叫设置不等于选择手动；前面的步骤 3) 专门处理尚未收到该指示的情况。（§10.1.1.3.2；步骤 8)；对照此前的步骤 3)）

## 适用边界

这里规定 T-PF 选择哪个接通流程，不代表被叫已接听或媒体已通。步骤 7)、8) 都要求来件没有 Answer-Mode；它们没有给已有该头或配置值不匹配的情况指定默认分支。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照被叫客户端如何判断接听方式，与参与功能选择流程区分。](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
- [对照始发侧对 2xx 中 MKFC-GKTPs 的处理：响应方向和所指客户端不同。](handle-originating-on-demand-group-invite-response-at-participating-function.md)
- [回看被叫侧尚未收到设置时的拒绝](check-incoming-prearranged-group-invite-at-terminating-participating-function.md)
