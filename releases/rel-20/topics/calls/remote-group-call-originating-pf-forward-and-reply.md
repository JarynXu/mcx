# 发起侧参与功能把远程组呼 MESSAGE 发给谁？下游 2xx 算不算呼叫成功？

**下一条 MESSAGE 按组找控制功能，不按资源列表去找用户。** [发起侧检查](remote-group-call-originating-pf-admission.md)通过后，参与 MCPTT 功能（PF）从入站 MCPTT 信息正文的 `<mcptt-request-uri>` 取出组 G 的标识，确定与 G 关联的控制 MCPTT 功能的公共业务标识（PSI）。它按 TS 24.229 和 RFC 3428 新建 SIP MESSAGE，用这个 PSI 作出站 SIP `Request-URI`，并按 TS 24.229 发送。不要把这一步与[客户端第一次发 MESSAGE 时填写的 Request-URI](remote-group-call-request-addressing-and-result.md)混为一谈。

**跨系统时这个 PSI 可以指向谁？** 控制功能可以在主系统，也可以在伙伴系统。若伙伴系统属于不同信任域，PSI 可标识伙伴的入口 MCPTT 网关，主系统也可经自己的出口 MCPTT 网关转送。条文没有指定 PF 怎样查出控制功能或入口网关的 PSI，也没有指定怎样选路经过出口网关。这不是每次跨系统都要经过一对网关的规定。

| 出站 MESSAGE 的位置 | PF 写入什么 |
|---|---|
| `application/vnd.3gpp.mcptt-info+xml` 和 `application/resource-lists+xml` | 复制收到的两份正文的内容；MCPTT 信息正文按附录 F.1 构造。复制后，须将 `<mcpttinfo>/<mcptt-Params>/<mcptt-calling-user-id>` 设为步骤 2 从**入站** `P-Asserted-Identity` 确定的发送用户 MCPTT ID。不能把整个正文当成不经处理的字节串。 |
| `P-Asserted-Identity` | 填**发出这条消息的 PF 自身的 PSI**，不是原发送用户的公共用户标识，也不是组控制功能的 PSI。 |
| `Accept-Contact` | 分别包含 `g.3gpp.mcptt` 和 `g.3gpp.icsi-ref`（值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`）两个特征标签；两个条目都带 `require`、`explicit` 参数（RFC 3841）。 |
| `P-Asserted-Service` | 填同一 MCPTT ICSI，按 TS 24.229 编码。 |

**如何答复发来 MESSAGE 的客户端？** 下游回任一 SIP 2xx，PF 须**生成 SIP 200 OK** 回给客户端，不照搬下游的成功码；下游回 SIP 4xx、5xx 或 6xx，则须将收到的错误响应转给客户端。该 200 只回答这次 MESSAGE，不说明 B 已经向 G 发起组呼。B 是否成功要看它另发的[结果 MESSAGE](remote-group-call-target-outcome-message.md)。

下一段可按角色查：[控制功能收到消息后检查什么](remote-group-call-controlling-function-admission.md)、[控制功能怎样向参与功能路由并回包](remote-group-call-controlling-function-route-and-reply.md)、[终止侧参与功能怎样投递给客户端](remote-group-call-terminating-pf-delivery.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.3.1 步骤 2、4–14，注 2–6 及末两段。业务结果的出处见 §10.1.5.2.1 末段及 §10.1.5.2.2 结果 MESSAGE。
