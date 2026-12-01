# 临时组紧急告警：CF 何时允许发起，200 和收件通知各带什么？

控制 MCPTT 功能（CF）接受临时组紧急告警发起后，**先确定参与者并发告警，再答复原请求 200。缓存发起记录后，CF 另发一条告诉发起者“告警请求已收到”的 SIP MESSAGE**。原事务的 200 和另发的收件通知都不证明每个参与者已经收到告警。

本页的入口是发往 CF 公共服务身份（PSI）的 SIP MESSAGE：Content-Type 为 `application/vnd.3gpp.mcptt-info+xml`，正文 `mcpttinfo/mcptt-Params/anyExt` 含 `adhoc-alert-ind`。见[§6.3.1.3 的请求分类](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=103)。这里看 **CF 收到的**报文；发起 PF 怎么识别发起者、怎么把请求送到 CF，见[PF 转发](adhoc-group-alert-pf-forwarding.md)。

## 收到请求，什么时候回 500 或 403？

| CF 检查什么 | 处理 |
| --- | --- |
| 资源不足导致无法处理，或存在拥塞风险 | **可**拒绝并回 500，可按 RFC 3261 加 `Retry-After`。没在此拒绝才继续。告警指示为 `true` 时，注 1 允许按本地策略接收，并不强制放行或免去后面的检查。 |
| 某个 `Accept-Contact` 头字段不含条文要求的 `g.3gpp.icsi-ref=urn:urn-7:3gpp-service.ims.icsi.mcptt` | **须**回 403 并停止。第 2 项未单列整个 `Accept-Contact` 头缺失的情形，也没规定给这笔 403 填下面的告警正文。 |
| 通过前面的检查，正文 `adhoc-alert-ind=false` | 按 [§12.1A.3.2 处理撤销](adhoc-group-alert-cancellation-cf.md)，跳过本页剩余步骤；不是发起被拒。 |
| 通过前面的检查，正文 `adhoc-alert-ind=true`，但发起未获授权 | **须**回 403，按 TS 24.229 发送并停止。响应还须带附录 F.1 所规定类型的 MCPTT 信息正文，其中 `mcpttinfo/mcptt-Params/anyExt/adhoc-alert-ind=false`。 |

发起授权查**发起用户的 MCPTT ID 对应的用户档**。按 [§6.3.3.1.13.8](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=140)，`ruleset/rule/actions/allow-activate-adhoc-group-emergency-alert` 为 `true` 才把请求判为获授权；为 `false` 或缺少该元素则判未获授权。本页面不补写多条规则冲突时如何裁决，也不拿发起权限代替撤销权限。

## 已获授权：确定成员，回原请求，另发收件通知

1. CF 按**入站 MESSAGE** 的 `anyExt/call-participants-criterias` 确定符合的 MCPTT 用户。匹配办法留给实现，可用 CF 保存的预定义数据。如果正文 `mcptt-Params/mcptt-request-uri` 没给可接受的临时组身份（缺失或不可接受），CF **须创建临时组并生成关联的组身份**。不能据此推成每次告警都建新组。
2. CF 按 §12.1A.3.4 确定告警参与者并发送告警。是本地选还是要查询 PF，见[确定参与者](adhoc-group-alert-participant-determination.md)，不把查询回包或全员回复设为本条新条件。
3. CF 按 TS 24.229 生成并发送 **原 SIP MESSAGE 的 200 (OK)**。MCPTT 信息正文须带本条确定的 `mcptt-calling-group-id`，以及 `anyExt/call-participants-criterias`。发出这个响应后，CF 须缓存“该 MCPTT 用户已发起临时组紧急告警”。
4. CF 另按 §6.3.3.1.20 生成**收件通知请求**，按 TS 24.229 发往**发起 PF**。正文 `mcptt-client-id` 沿用收到的请求，`mcptt-calling-group-id` 写本条确定的临时组身份；`anyExt` 须含 `adhoc-alert-ind=true`、`adhoc-alert-ind-rcvd=true` 和 `call-participants-criterias`。
5. 第 4 项另要求 CF 按 §12.1A.3.3 持续纳入符合者、移除不再符合者。之后谁收到通知、谁有权收名单，查[变化通知与名单](adhoc-group-alert-ongoing-notifications.md)。

**组身份不是收件者地址。** 第 3(b)(vii) 项称目的地为发起 PF；所引[收件通知构造条款](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=145)按报告方向称其为目标用户关联的终接 PF。请求行填该 PF 的 PSI，正文 `mcptt-request-uri` 填目标用户的 MCPTT ID，`P-Asserted-Identity` 填 **CF 的 PSI**。`Accept-Contact` 要提供 `g.3gpp.mcptt` 与带上述 MCPTT ICSI 的 `g.3gpp.icsi-ref`，两项分别带 `require` 和 `explicit`。这是出站构造，不是给入站 403 增加检查项。之后 [PF 怎样把报告发向原发起客户端](adhoc-group-alert-delivery-report-pf.md)是另一条款；条件修改的结果另见 [CF 处理条件修改](adhoc-group-alert-participant-criteria-cf.md)。

**200 和收件通知都必须带条件，条件值的回指有差异。** 第 3(b)(iii)(A)(II) 和第 3(b)(vi)(C)(III) 都把出站条件值指向 [§17.4.6.1 第 5(b) 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=681)。其中第 (i) 项描述向 PF 构造查询时，条件值取自入站 **SIP INVITE**，或按本地策略修改；本节入口却是 **SIP MESSAGE**。可确定入站匹配看本次 MESSAGE，也可确定两份出站正文都必须有条件字段；该回指不能据以改成“两份都原样复制本次 MESSAGE”，也没有增加“先收到 INVITE”的前提。

依据：[3GPP TS 24.379 V19.4.0 §12.1A.3.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=564)，印刷页 563–565，受引条款见正文。[结构化条件](adhoc-group-alert-initial-authorization-cf.json)。
