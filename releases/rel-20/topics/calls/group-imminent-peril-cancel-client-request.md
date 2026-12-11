# 预安排组没有通话时，客户端怎样请求撤销组的紧迫险情状态？

先看**该组**有没有正在进行的 MCPTT 通话，不是看发起人自己有没有在说话。用户要求撤销预安排组正在生效的紧迫险情状态、组内又没有通话时，客户端须生成 SIP `MESSAGE`。它要改变的是**组状态**，不是要挂断一通电话。规范假定这条 MESSAGE 在对话外发送（注 1），并未把这句话写成强制条件。若该组呼仍在进行，走的是[会话内 re-INVITE 分支](cancel-in-progress-imminent-peril-at-prearranged-group-client.md)。

整个在网流程还涉及参与 MCPTT 功能和控制 MCPTT 功能。这里只看发起客户端。

**先查取消权限。** 客户端按 §6.2.8.1.A 和 §6.2.8.1.10 判断权限。用户无权撤销时，客户端宜向用户说明原因，须跳过此条其余步骤。因此不会走到发送步骤。提示是 `should`，停止是 `shall`。

条号按 V20.1.0 原文保留：本版能找到 §6.2.8.1.10 的授权判定条文，找不到标题编号为 §6.2.8.1.A 的条文。

有权继续时，请求按 TS 24.229 和 RFC 3428 构造。不要把下列三个标识填到同一个位置：

| 位置 | 填什么 |
|---|---|
| SIP `Request-URI` | 为发起用户服务的参与 MCPTT 功能的公共业务标识（PSI）。 |
| MCPTT 信息正文的 `<mcptt-request-uri>` | 要撤销紧迫险情状态的 MCPTT **组标识**。同层的 `<imminentperil-ind>` 须为 `false`。 |
| 同一正文的 `<mcptt-client-id>` | 发起请求的 MCPTT **客户端 ID**，不是用户的公共用户标识。 |

正文类型为 `application/vnd.3gpp.mcptt-info+xml`（附录 F.1）。表中的正文元素都直接放在 `<mcpttinfo>/<mcptt-Params>` 下。若需要携带已激活的功能别名，须在同层的 `<anyExt>/<functional-alias-URI>` 填入所用别名的 URI；客户端如何获知某个 MCPTT ID 已激活的别名，见 §9A.2.1.3（注 2）。

**SIP 头域：** `P-Preferred-Service` 须携带 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 TS 24.229 编码、依 RFC 6050 填写。`Accept-Contact` 须以 `g.3gpp.icsi-ref` 携带同一 ICSI，并带上 `require` 与 `explicit` 两个参数（RFC 3841）。`P-Preferred-Identity` 可带；带时填发起方的公共用户标识。

接下来是[发起端发送前后的组状态](group-imminent-peril-cancel-client-state.md)。另一个客户端收到[撤销通知 MESSAGE](group-imminent-peril-cancel-client-notification.md)，属于接收通知的流程，不是这里构造的请求。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.6.1、§10.1.6.2.1 引句、注 1、步骤 1–6 及注 2。
