# 控制 MCPTT 功能怎样把远程改选 MESSAGE 发到目标侧？收到 2xx 后给谁回什么？

控制功能要区分三个地址：**组 ID、这一条 MESSAGE 要送达的用户 ID、下一跳服务的 PSI**（公共服务标识）。假设请求要把 B 的已选组改成 G：出站 MCPTT 信息体的 `<mcptt-calling-group-id>` 是 G，`<mcptt-request-uri>` 是 B，SIP 请求行里的 Request-URI 则是服务 B 的终止侧参与功能的 PSI。

| 出站位置 | 从哪里取值 |
|---|---|
| MCPTT 信息体的 `<mcptt-calling-group-id>` | 复制收到的 `application/vnd.3gpp.mcptt-info+xml` 正文时，将入站信息体 `<mcptt-request-uri>` 的组标识写入这里。 |
| 同一信息体的 `<mcptt-request-uri>` | 写入入站 `application/resource-lists+xml` 正文中 `resource-lists/list/entry` 的 `uri` 属性所含的目标 MCPTT 用户 ID。回传改选结果也是一条新的 MESSAGE，此处的目标取自**这条** MESSAGE 的资源列表。 |
| SIP Request-URI | 写入与本条消息目标用户关联的终止侧参与 MCPTT 功能的 PSI，而不是上面的组 ID 或用户 ID。 |

控制功能在[准入检查](remote-group-selection-controlling-function-admission.md)通过后，须按 TS 24.229 和 RFC 3428 生成出站 SIP MESSAGE。上表的正文复制和改写适用于传改选请求及传改选结果的 MESSAGE；步骤 7 从入站资源列表**取值**，没有规定把整个资源列表复制到出站报文。只有符合步骤 8a 条件的改选请求才要求添加“须先归属”标记。

按 RFC 3841，出站 `Accept-Contact` 须携带两项标签：`g.3gpp.mcptt`，以及值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref`；两项各带 `require` 和 `explicit` 参数。`P-Asserted-Service` 须为同一 ICSI 值，`P-Asserted-Identity` 须为**控制功能自己**的 PSI。控制功能按 TS 24.229 发送。

**跨系统怎么走？** 终止侧参与功能可以在主系统，也可以在伙伴系统。如果该伙伴系统属于其他信任域，Request-URI 的 PSI 可以标识伙伴侧的入口 MCPTT 网关，主系统也可以经自己的出口 MCPTT 网关转送。规范没有在这里规定怎样找终止侧参与功能或伙伴入口网关的 PSI，也没有规定主系统怎样经出口网关选路。

**本跳的 SIP 响应不是换组结果。** 收到出站 MESSAGE 的 `2xx` 时，控制功能须**生成 200 OK** 并回给发起侧参与功能；收到 `4xx`、`5xx` 或 `6xx` 时，须把收到的错误响应转给同一方。不要把所有成功响应都原样转发，也不要把这个 200 当成目标已完成换组；业务结果看[目标客户端单独发送的结果 MESSAGE](remote-selected-group-target-outcome-message.md)。上游和下游各自怎样处理 SIP 响应，分别见[发起侧参与功能](remote-group-selection-originating-pf-forward-and-reply.md)、[终止侧参与功能](remote-selected-group-terminating-pf-delivery.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.4 步骤 4–12、注 1–5 及步骤 12 后两段。
