# A 让 B 发起组呼，控制 MCPTT 功能什么时候拒绝？

**如果 B 还没有归属目标组 G，控制功能必须拒绝这个远程组呼请求。** 判断的是将要发起组呼的 **B**，不是提出请求的 A。B 后来发回呼叫结果时，用的是另一条 SIP MESSAGE 请求；它也要过前三项检查，但不因承载结果而触发最后一项。

| 按 §10.1.5.4 的处理顺序 | 控制功能怎样处理 |
|---|---|
| 1. 因资源不足而无法处理，或存在拥塞风险 | **可以**回 SIP `500` 拒绝；若回 500，**可以**按 RFC 3261 带 `Retry-After`。未据此拒绝则继续。 |
| 2. 入站 `Accept-Contact` 没有取指定 MCPTT ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` 标签 | **必须**回 SIP `403` 并停止。 |
| 2A. 组文档的 `<list-service>` 含 `<preconfigured-group-use-only>`，且值为 `true` | **必须**回 `403`，按 §4.4 带 Warning 文本 `167 call is not allowed on the preconfigured group`，并停止。 |
| 3. 业务类型是发起请求，且 B 未归属 G | **必须**回 `403`，按 §4.4 带 Warning 文本 `120 user is not affiliated to this group`，并停止。 |

**最后一项怎样认出 B 和 G？** 在入站 MCPTT 信息体 `mcpttinfo/mcptt-Params/anyExt` 中，`<request-type>` 必须是 `remotely-initiated-group-call-request` 才走此分支。B 的 MCPTT 用户 ID 来自入站资源列表 `resource-lists/list/entry` 的 `uri` 属性；G 的组标识来自入站 MCPTT 信息体的 `<mcptt-request-uri>`。控制功能按 §6.3.6 判断两者的归属关系。业务结果用 `<response-type>` 标识，不是这个 `<request-type>`。

不要套用[远程改选已选组的资格判断](remote-group-selection-controlling-function-admission.md)：改选流程在目标未归属时还查有无归属资格；这里没有“有资格就让 B 先归属”的分支。

[A 怎样填入用户和组](remote-group-call-request-addressing-and-result.md)；[发起侧参与功能如何检查 A 的身份和权限](remote-group-call-originating-pf-admission.md)；[控制功能放行后怎样改写地址](remote-group-call-controlling-function-route-and-reply.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.4 引句及步骤 1–3；两类入站 MESSAGE 的识别见 §6.3.1.3。改选组的对照依据是 §10.1.4.4 步骤 3、8a。
