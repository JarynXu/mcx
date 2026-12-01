# 临时组紧急告警：PF 怎样把送达报告转给原发起客户端？

原告警发起客户端收到的送达报告是**另一条 SIP MESSAGE 请求**。转发这条报告的是终接参与 MCPTT 功能（PF）。这里的“终接”指报告这一次的方向；报告的目的地仍是**原告警发起客户端**。

如果要看 CF 在初次发起流程何时生成这份收件通知，先查[CF 发起准入与收件通知](adhoc-group-alert-initial-authorization-cf.md)。

终接 PF 收到发给自己公共服务身份（PSI）的 SIP MESSAGE，且 `application/vnd.3gpp.mcptt-info+xml` 正文含 `adhoc-alert-ind-rcvd`，才进入这段处理。条款写的是**元素存在**，没要求 PF 在这里检查它为 `true` 或核对客户端 ID。这不同于[客户端收到撤销结果时如何匹配](adhoc-group-alert-cancellation.md)。

## 查绑定用正文，出站地址的取值原文有出入

若资源不足而无法处理，或存在拥塞风险，PF **可**用 SIP 500 拒绝，并**可**按 RFC 3261 附 `Retry-After`；拒绝后不再转发。否则按下表查找地址。

| 位置 | V19.4.0 明写的对象 |
| --- | --- |
| 入站请求行（开头） | `Request-URI` 是终接 PF 的 **PSI**。 |
| 查绑定（第 2、3 项） | 从入站 XML 的 **`mcptt-request-uri`** 读出 MCPTT ID，查该 ID 与公共用户身份（PUI）的绑定。不存在就必须回 404，存在才继续。这里未另列绑定过期或 Warning 141。 |
| 出站请求行（第 4(b) 项） | 出站 `Request-URI` 应填用户 **PUI**；但原文将关联的用户 MCPTT ID 写成来自**入站 SIP 的 `Request-URI`**。 |

三处都在[同一条款、同一印刷页](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=562)。可以确定查绑定的键、出站地址的身份类型和发送方向；**不能把第 4(b) 项的入站请求行悄悄换成 XML 元素，也不能把 PF 的 PSI 当作用户的 MCPTT ID**。这一版的本条没有说明如何调和两处写法。

## 转发报告时保留什么，2xx 又说明什么？

PF 须按 TS 24.229 和 RFC 3428 生成新的 SIP MESSAGE，复制所收 MCPTT 信息正文。入站有 `Accept-Contact` 或 `Reject-Contact` 时，须按 RFC 3841 带上收到的所有这类头、特征标签、对应值和参数。出站 `P-Asserted-Identity` 写 PF 自己的 PSI。PF 按 TS 24.229 将这条请求发往原告警发起客户端。

若收到对**这条出站报告请求**的 SIP 2xx，PF 须按 TS 24.229 处理。本条没有另写“收到 2xx 就新建一条业务送达报告”。例如，若看到的只有[原告警转发事务的 200](adhoc-group-alert-pf-forwarding.md)，就还没看到这里的报告请求；看到 PF 发出了报告，也不能据此断定全组终端都收到、或用户已经阅读告警。

依据：[3GPP TS 24.379 V19.4.0 §12.1A.2.3](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=562)，印刷页 561。[结构化条件](adhoc-group-alert-delivery-report-pf.json)。
