# 预建立聊天组呼：REFER 带关联组标识时，参与功能把 INVITE 发给谁，报文里填哪个组？

始发侧参与 MCPTT 功能从客户端收到 REFER。若其 `application/vnd.3gpp.mcptt-info+xml` 消息体含 `<associated-group-id>`，参与功能把资源清单里的目标组标识判作临时组标识（TGI）或基于预配置组的重组标识。它须先按 TS 24.229 向客户端发送 **REFER 的 200 OK**，再按 §6.3.2.1.10 生成 INVITE。此时下游 INVITE 尚未发出，这个 200 不表示组呼已经接通。

**INVITE 的 SIP 地址和正文取不同的值：**

| 出站位置 | 取值 |
|---|---|
| SIP `Request-URI` | 取与 REFER 中**关联组标识**对应的非控制 MCPTT 功能的公共服务标识（PSI）。 |
| `application/vnd.3gpp.mcptt-info+xml` 中的 `<mcptt-request-uri>` | 沿 REFER 的 `Refer-To` 头中的 `cid` URL 找到 `application/resource-lists` 消息体，复制其中 `<entry>` 的 `uri` 属性里的**目标组标识**。 |

分支入口把元素写成 `<associated-group-id>`，步骤 3 的拼写却是 `<associated-gourp-id>`。这处差异不能用来要求客户端再发送一个元素。

INVITE 须带 SDP offer。参与功能以建立预建立会话时协商的 SDP offer 为基础，计入该会话之后的修改；如果上述清单条目内的 SIP URI 在 headers 部分的 `body` 参数中另带了 SDP offer，也须纳入考虑。若收到的 REFER 带 `Resource-Priority`，INVITE 须按 TS 24.229 带上同值的头字段。

**位置报告**只看本分支步骤 7：先按 §6.4 判断，REFER 是否隐式请求把话权授予始发客户端。若是，再按主叫用户的 MCPTT ID 查其配置档（见 TS 24.484）。以下两种处理都要求 `<ruleset>` 中的 `<allow-location-info-when-talking>` 为 `true`：

- 来件已有 `application/vnd.3gpp.mcptt-location-info+xml` 消息体，且其 `<location-info>` 根元素内有 `<Report>`：须将这份消息体复制进 INVITE。
- 上一组条件不满足，但参与功能已有始发客户端的位置且配置仍为 `true`：须在 INVITE 中放入同类型的位置消息体，在 `<location-info>` 内带 `<Report>`。此处未要求主动定位。

步骤 8 单独规定参与功能须按 TS 24.229 发送 INVITE，不以步骤 7 加入位置报告为前提。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.2.1，有关联组标识的 REFER 分支，分支引句与步骤 1–8。

相关：[REFER 不含关联组标识时怎样选择控制功能](chat-preest-pf-controlling-psi-and-refer-200.md)；[客户端如何填写目标组与关联组](chat-preest-refer-identity-regroup-and-extensions.md)；[客户端发的是按需 INVITE 而非预建立会话 REFER 时，另查该路径](chat-pf-associated-group-invite-and-sdp.md)。
