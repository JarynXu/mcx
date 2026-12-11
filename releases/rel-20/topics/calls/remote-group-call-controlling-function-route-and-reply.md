# 远程发起组呼时，控制功能怎样把组、用户和下一跳写进 MESSAGE？

A 让 B 呼叫组 G。控制功能[检查通过](remote-group-call-controlling-function-admission.md)后，按 TS 24.229 和 RFC 3428 **新建一条 SIP MESSAGE**。出站信息体里同时有 G 和 B：前者说要呼叫哪个组，后者说这条 MESSAGE 要送给哪个用户。SIP 请求行里写的又是一个服务地址。

| 控制功能在出站 MESSAGE 中写哪里 | 写什么 |
|---|---|
| MCPTT 信息体的 `<mcptt-calling-group-id>` | 复制入站 `application/vnd.3gpp.mcptt-info+xml` 正文时，把入站 `<mcptt-request-uri>` 中的**组标识 G**写到这里。不是 `<mcptt-calling-user-id>`。 |
| 同一正文的 `<mcptt-request-uri>` | 写入入站 `application/resource-lists+xml` 正文 `resource-lists/list/entry` 的 `uri` 属性中的**用户 MCPTT ID**。去程是 B；在[B 发回的结果 MESSAGE](remote-group-call-target-outcome-message.md)中，资源列表指向 A，故回程用 A。 |
| SIP 请求行的 `Request-URI` | 取服务于出站 `<mcptt-request-uri>` 所指用户的**终止侧参与 MCPTT 功能的公共服务标识（PSI）**，不填组或用户 ID。 |
| `P-Asserted-Identity` | 控制 MCPTT 功能**自己**的 PSI，不是接收方的 PSI，也不是 A 或 B 的身份。 |

上面的正文复制和改写对业务请求和结果都适用。步骤 7 要从资源列表取用户 ID，没有要求控制功能把整个列表再复制出去。[发起侧参与功能](remote-group-call-originating-pf-forward-and-reply.md)另有填写 `<mcptt-calling-user-id>` 和复制资源列表的步骤。

**其余必填头。** 按 RFC 3841，`Accept-Contact` 须带 `g.3gpp.mcptt` 和取值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref`；两项各带 `require` 和 `explicit` 参数。`P-Asserted-Service` 须带同一 ICSI 值。控制功能按 TS 24.229 发送。

**对端在哪？** 终止侧参与功能可在主系统，也可在伙伴系统。若伙伴系统属于不同信任域，目的 PSI 可以标识伙伴侧的入口 MCPTT 网关，主系统也可以经本侧的出口 MCPTT 网关转送。规范没有规定怎样确定终止侧参与功能或伙伴入口网关的 PSI，也没有规定主系统的出口网关选路方法。

**下游回了什么，上游就收到什么吗？** [终止侧参与功能](remote-group-call-terminating-pf-delivery.md)把响应送回控制功能后，控制功能分两种处理：

- 收到出站 MESSAGE 的 SIP `2xx`：须**生成一个 200 OK** 并回给发起侧参与功能，不是把任一 2xx 原样转过去。
- 收到 `4xx`、`5xx` 或 `6xx`：须把**收到的错误响应**转给发起侧参与功能。

这个 200 属于 MESSAGE 事务；B 有没有成功发起对 G 的呼叫，要看另发的结果 MESSAGE。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.4 步骤 4–11、注 1–5 及末两段；去回程资源列表分别见 §10.1.5.2.1 步骤 3d–e、§10.1.5.2.2 结果 MESSAGE 步骤 1d–e；发起侧填写调用用户身份见 §10.1.5.3.1 步骤 7–9。
