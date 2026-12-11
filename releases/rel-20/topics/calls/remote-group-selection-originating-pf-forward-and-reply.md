# 远程改选组时，发起侧参与功能把 MESSAGE 转给谁，怎样回复客户端？

[入站检查](remote-group-selection-originating-pf-admission.md)没有终止流程时，发起侧参与 MCPTT 功能按 TS 24.229 和 RFC 3428 **新建一条发往控制功能的 SIP MESSAGE**。这次至少要分清三个身份：

| 出站 MESSAGE 的位置 | 参与功能须填什么 |
|---|---|
| SIP `Request-URI` | 从入站 MCPTT 信息正文的 `<mcptt-request-uri>` 取**组标识**，找到服务该组的控制 MCPTT 功能，填步骤 4 确定的公共业务标识（PSI）。 |
| 信息正文 `<mcptt-Params>/<mcptt-calling-user-id>` | 填**发送本条 MESSAGE 的用户**的 MCPTT ID，由入站 `P-Asserted-Identity` 中的公共用户标识确定。 |
| 出站 `P-Asserted-Identity` | 填**参与功能自己**的 PSI，不照抄入站用户身份。 |

控制功能可在主系统或伙伴系统。如果伙伴系统属于另一信任域，所用 PSI 也可以标识伙伴系统的入口 MCPTT 网关；主系统可经自己的出口 MCPTT 网关路由。怎么找出控制功能或伙伴入口网关的 PSI、主系统怎么经出口网关路由，不在本规范范围内。

参与功能须将入站 `application/vnd.3gpp.mcptt-info+xml` 正文内容复制进按附录 F.1 组织的同类型正文，再按上表填写发送用户；另一份 `application/resource-lists+xml` 正文内容也须复制。出站 `Accept-Contact` 须分别带 `g.3gpp.mcptt` 和取 MCPTT ICSI 值的 `g.3gpp.icsi-ref`，两项都带 `require`、`explicit`（RFC 3841）。同一 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 按 TS 24.229 编码写入 `P-Asserted-Service`，随后按 TS 24.229 发送。

**下游回 2xx：**参与功能须生成 SIP 200 (OK)，回给发出本条 MESSAGE 的客户端。**下游回 4xx、5xx、6xx：**须把收到的错误响应转回客户端。这里没有给 3xx 指定同样的处理。A 收到对原请求的 200，并不说明 B 已经换组；B 用[另一条结果 MESSAGE](remote-selected-group-target-outcome-message.md)报告成败，A [读其正文](remote-group-selection-client-request-and-outcome.md)才知道业务结果。

下一跳：[控制功能检查什么](remote-group-selection-controlling-function-admission.md)、[控制功能如何改写目标并转发](remote-group-selection-controlling-function-route-and-reply.md)。对照：[终止侧参与功能如何投递及回送响应](remote-selected-group-terminating-pf-delivery.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.3.1 步骤 2、4–14、注 2–6 和其后的两个 SIP 响应段；业务结果判读见 §10.1.4.2.1 末段。
