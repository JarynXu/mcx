# MCPTT 临时组告警：CF 修改参与者条件，200 和结果 MESSAGE 各确认什么？

控制 MCPTT 功能（CF）收到参与功能（PF）送来的条件修改请求后，**先按收到的条件找参与者并送告警，再答复原请求 200，随后发一条独立的结果 MESSAGE**。200 答的是这次 SIP 事务；本条规定组和条件放在结果 MESSAGE。两者都不是全员收件回执。

## 什么时候在 CF 被拒绝？

- **资源不足导致无法处理，或有拥塞风险：**CF **可**回 500，也**可**附 `Retry-After`；未因这一步拒绝才继续。若请求的告警指示为 `true`，注 1 允许 CF 按本地策略接收，不强制放行，也不豁免下一项检查。
- **`Accept-Contact` 未包含带指定值的媒体特征标签：**检查的是 `g.3gpp.icsi-ref` 及值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。CF 检查的是自己收到的 MESSAGE。不符合，CF **须**回 403，并停止后续处理。[PF 检查条件修改权限](adhoc-group-alert-participant-criteria-pf.md)是另一项，那个条款没写检查不通过的状态码。

## 通过后，哪一步发 200？

1. CF 从 MIME 正文 `application/vnd.3gpp.mcptt-info+xml` 的 `mcpttinfo/mcptt-Params/anyExt/call-participants-criterias` 取条件，须确定哪些 MCPTT 用户符合。匹配算法由实现决定，可用 CF 存好的预定义数据。第 3(a) 项要求按 §12.1A.3.4 确定临时组告警参与者并发送告警。
2. CF 须按 TS 24.229 **生成并发送 SIP 200 (OK)**，应答收到的修改请求。第 3(b)–(d) 项列出的顺序是先生成、发送 200，再缓存“该 MCPTT 用户已发起临时组紧急告警”这条信息。该条款没要求先收齐成员的告警响应。
3. CF 须另按 §6.3.3.1.20 生成告知发起者成功收件的 MESSAGE，第 4 项按 TS 24.229 将它发往 PF。这不是原请求的第二个 SIP 响应。

## 独立结果 MESSAGE 写哪三个身份？

| 放在哪里 | 写什么 |
| --- | --- |
| SIP 请求行 `Request-URI` | §6.3.3.1.20：目标 MCPTT 用户所关联的终接 PF 的公共服务身份（PSI）。 |
| 正文 `mcptt-Params/mcptt-request-uri` | §6.3.3.1.20：目标用户的 MCPTT ID。PF 用它查终端用户绑定。 |
| 正文 `mcptt-Params/mcptt-calling-group-id` | §12.1A.3.7：临时组身份；不是上面两种地址。 |

生成结果 MESSAGE 时，`P-Asserted-Identity` 写 CF 的 PSI。按 §6.3.3.1.20，`Accept-Contact` 中的 `g.3gpp.mcptt` 标签和带 MCPTT ICSI 值的 `g.3gpp.icsi-ref` 标签，各带 `require` 和 `explicit`。这是**出站构造**，不添作本条入站 403 的条件。

在同一份 `application/vnd.3gpp.mcptt-info+xml` 正文，`mcptt-Params/mcptt-client-id` 取入站请求里的值；`mcptt-Params/anyExt` 须带 `resp-type=ad-hoc-emergency-alert-participant-criteria-modification`、`adhoc-alert-ind-rcvd=true` 和 `call-participants-criterias`。第 3(e) 项要求带条件元素，没说它的值必须逐字复制入站内容。回到终端后，参见[客户端从哪两个字段保存结果](adhoc-group-alert-participant-criteria-client.md)。

第 5 项另要求按**入站**条件持续纳入符合的用户、移除不再符合的用户，调用 §12.1A.3.3。本页只指出两个引用入口：本次确定参与者和发告警调用 §12.1A.3.4，持续增删调用 §12.1A.3.3。后者见[持续告警通知与名单](adhoc-group-alert-ongoing-notifications.md)。前者继续引用 §17.4.6.1；其第 5(b)(i) 项描述的是从收到的 **SIP INVITE** 取得值或依策略修改，而本页入口是 **SIP MESSAGE**，不能自行把下层回指改成 MESSAGE。这里也不套用 §12.1A.3.6 的 PF 发起成员修改流程。

另见[告警确定参与者的入口](adhoc-group-alert-participant-determination.md)，区分 CF 在本地选人、查询 PF 和停止确定。

依据：TS 24.379 V19.4.0 [§12.1A.3.7](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=568)（印刷页 567–568）；[§6.3.3.1.20](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=145)（印刷页 144，结果构造）；[§17.4.6.1 第 5(b)(i) 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=681)（印刷页 680，仅核对回指措辞）。[结构化条件](adhoc-group-alert-participant-criteria-cf.json)。
