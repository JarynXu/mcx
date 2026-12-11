# 发起侧参与功能把组紧迫险情撤销请求发给谁，又怎样回复客户端？

发起侧参与 MCPTT 功能（PF）通过[身份和组归属检查](group-imminent-peril-cancel-originating-pf-admission.md)后，用入站 MCPTT 信息正文 `<mcptt-request-uri>` 里的**组标识**查组的控制 MCPTT 功能。它按 TS 24.229 和 RFC 3428 新建 SIP `MESSAGE`，出站 `Request-URI` 填查得的公共业务标识（PSI），不是照抄组标识。

这个 PSI 可以标识主系统或伙伴系统中的控制功能。若伙伴系统属于不同的信任域，PSI 也可标识**伙伴系统的入口网关**；主系统还可以经**本系统的出口网关**路由请求。规范没有规定如何求出 PSI，也没有规定如何经出口网关选路。

出站 MESSAGE 有三个容易混淆的位置：

| 位置 | PF 怎么填 |
|---|---|
| MCPTT 信息正文 | 须将收到的 `application/vnd.3gpp.mcptt-info+xml` 正文内容复制到同类型的出站正文，再把 `<mcptt-Params>/<mcptt-calling-user-id>` 设为先前从入站身份绑定查得的**用户 MCPTT ID**。 |
| `P-Asserted-Identity` | 须填**本参与功能的 PSI**。它和正文里的发送用户不是同一身份。 |
| 服务标识 | 须以 `Accept-Contact` 分别带上 `g.3gpp.mcptt` 和取值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref`，两项均带 `require` 与 `explicit`。还须在 `P-Asserted-Service` 中携带同一 ICSI，按 TS 24.229 编码。 |

PF 须把新建的 MESSAGE 发往控制功能的方向。下游对它回 **SIP 2xx** 时，PF **须生成一份 SIP 200 OK**，把自身 PSI 填进响应的 `P-Asserted-Identity` 后发给发起客户端。如果下游回的是 **4xx、5xx 或 6xx**，PF 须把收到的错误响应转交客户端。这里的 200 是 PF 对原请求的应答，不是发给其他客户端的[撤销通知](group-imminent-peril-cancel-client-notification.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.6.3.1.1 步骤 2、5–14、注 2–6 及末尾的成功、错误响应分支。
