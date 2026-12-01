# MCPTT 5G MBS：参与功能怎样处理监听和即将删除报告？

参与 MCPTT 功能（PF）收到客户端发来的 SIP MESSAGE 后，按两份正文判断：`application/vnd.3gpp.mcptt-info+xml` 的 `mcptt-request-uri` 要给出本 PF 所服务的 MCPTT ID；`application/vnd.3gpp.mcptt-mbs-usage-info+xml` 中的状态元素决定用哪条处理规则。§14B.2.3 分别写了两个入口，没有规定两者互斥或谁优先。

## 监听报告沿用既有监听分支

MBS 正文含 `mbs-listening-status` 时，PF 按 §L.3.4 的术语映射执行 §14.2.3 的 **MBMS 承载监听状态**分支。被引分支核验 `P-Asserted-Identity` 中的公共用户身份是否与正文 MCPTT ID 绑定。匹配后：

- `listening`：有 `session-id` 时通知对应业务会话的子信道监听状态；`general-purpose=true` 时另通知通用子信道监听状态。
- `not-listening`：有 `session-id` 时通知对应业务会话不再监听；`general-purpose=false` 时另通知不再监听通用子信道。该分支还须按 TS 24.380 与媒体面交互，不以这两个可选字段为前提。

被引分支的注 2 说明：客户端报告不再监听通用子信道，表示它也不再监听正在进行的会话中先前报过 listening 的子信道；这不表示退出组呼。这里没有回引旧 MBMS 暂停分支；监听报告也不是[组播接收意愿](mbs-multicast-reception-intention.md)或音频送达的证据。

## 撤公告状态说的是即将删除，或不再面临删除

MBS 正文含 `mbs-session-de-announcement-status` 时，§14B.2.3 自己要求 PF 验证 `P-Asserted-Identity` 中的公共用户身份与正文 MCPTT ID 的绑定。匹配后才按状态解释：

| 状态 | PF 必须怎样理解 | PF 可以怎样处理 |
| --- | --- | --- |
| `deleting` | 标识指向的 MBS 会话即将删除。减少或停止该会话和/或 `other-mbs-session-id` 所列部分会话上的流量，有可能避免删除。 | 可按实现或配置立即处置上报客户端及监听同一会话的其他客户端，例如改走单播、降低速率、停止流量或调整抢占优先级。 |
| `not-deleting` | 标识指向的会话不再面临即将删除。 | 可按实现或配置立即处置同一范围的客户端，例如恢复此前削减或停止的流量。 |

状态不证明会话已删除或流量已恢复，也不证明可选处置已执行。以上两条不为所有身份不匹配指定统一的 SIP 错误。[PF 发出的公告更新和撤销](mbs-session-announcement-update-and-cancellation.md)另查。

## 本版有两处字段差异

§14B.2.3 的两个处理分支都写 `de-announcement-mbs-session-id`；§F.2A.2 的 XSD 和 §F.2A.3 的语义说明写 `deleted-mbs-session-id`。计数 `number-of-reported-sessions` 在 XSD 是 `xs:integer`，语义说明把它称为十六进制二进制数（hex binary），用来计 `deleted-mbs-session-id` 和 `other-mbs-session-id` 的出现次数总和。保留差异；这里不规定别名、优先级或兼容解码。

查[客户端何时发送撤公告报告、怎样填 ID 和计数](mbs-de-announcement-client-report.md)，见发送侧 §14B.3.3.1/.2。

依据：TS 24.379 V19.4.0 [§14B.2.3，印刷页 598–599](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=599)；[§14.2.3 的监听分支，页 587](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=588)；[§L.3.4，页 814–815](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=815)；[§F.2A.2，页 736](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=737)、[§F.2A.3(2)(b–d)，页 739](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=740)。[结构化记录](mbs-listening-and-de-announcement-reception.json)
