# MCPTT 临时组紧急告警：客户端怎样发，2xx 改哪一个状态？

用户请求发起在网临时组紧急告警时，**客户端先查本人的发起权限，再把告警发给服务本人的参与 MCPTT 功能（PF）**。不用等到拿到临时组 ID 才能发；消息用参与者条件描述要找谁。本页只讲发起客户端，不把 MESSAGE 的 2xx 当成全组收件或紧急组呼接通。

## 谁可以发

客户端按发起用户的 MCPTT ID 取该用户的 MCPTT 配置档。仅当 `ruleset/rule/actions/allow-activate-adhoc-group-emergency-alert` 为 `true` 才获准；其他情况都未获准。未获准时，客户端**宜**向用户提示不允许发起，但**必须**跳过本过程余下步骤。查的是发起权限，不是取消权限，也不是 [DedicatedGroup 独立告警](standalone-group-alert.md)的组权限。依据：[§6.2.8.1.19](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=85)，印刷页 84–85。

## 获准后，MESSAGE 写什么

客户端依 TS 24.229 和 RFC 3428 生成 SIP MESSAGE。注 1 假定它在对话外发送；这不是额外的强制条件。

| 位置 | 本次请求的规则 |
| --- | --- |
| SIP Request-URI | **必须**是服务这位发起用户的参与 MCPTT 功能的公共服务身份（PSI）。不是临时组 ID，也不是某个候选成员的地址。 |
| `P-Preferred-Service` 与 `Accept-Contact` | 前者必须带 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；后者必须用 `g.3gpp.icsi-ref` 指定同一 ICSI，并带 `require`、`explicit` 两个头参数。 |
| `P-Preferred-Identity` | **可**携带，值是公共用户身份（public user identity）。这个头不是请求的目标地址。 |
| MCPTT 正文的基本字段 | `anyExt/adhoc-alert-ind=true`；`mcptt-client-id` 是**发起客户端**的 ID，不是用户的 MCPTT ID。`anyExt/call-participants-criterias` 须含至少一个参与者条件，多项用逗号分隔。 |
| MCPTT 正文中的临时组身份 | 需要带组身份时，才把该身份写到 `mcptt-request-uri`。注 2 说明，该身份可先前获知，也可由客户端按所需参数生成。它不改变上面请求行的目的地。 |

表中 MCPTT 正文是 `application/vnd.3gpp.mcptt-info+xml`，字段路径均从 `mcpttinfo/mcptt-Params` 起算。另有三项按各自条件写在 `anyExt` 下：客户端需要带已激活的功能别名时，`functional-alias-URI` 写所用别名的 URI（注 3 引 §9A.2.1.3）；用户要求应用优先级时，`user-requested-priority` 写用户给的值；用户要求附加信息时，`adhoc-additional-information` 写用户给的信息。用户请求优先级不等于网络已授予相应待遇。

**位置不能按可选字段处理。** 第 5 项要求按 [§6.2.9.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=94)（印刷页 93–94）带指定位置。它在 `application/vnd.3gpp.mcptt-location-info+xml` 正文中：`location-info/Report/ReportType` 为 `Emergency`。若已按 §13.3.2 收到 `EmergencyLocationInformation`，依配置填 `CurrentLocation`，余下步骤不再执行；无该配置时，`CurrentLocation` 必须含按附录 F.3.3 填写的 `CurrentCoordinate`，本地策略可再带该附录列出的其他位置项。

## 发出后，哪一个状态会变

客户端可在整体 `MCPTT emergency state` 尚未设置时设置它，也可把**临时组告警状态**置为 `AH-MEA 2: adhoc-emergency-alert-confirm-pending`。这两项均为 `may`；发送该 MESSAGE 则是 `shall`，按 TS 24.229 执行。

| 收到本次 MESSAGE 的响应 | 发起客户端的动作 |
| --- | --- |
| SIP 2xx，当前为 AH-MEA 2 | 必须转到 `AH-MEA 3: adhoc-emergency-alert-initiated`。没有这个前态，本条不规定同一跳转。 |
| SIP 4xx、5xx 或 6xx | 必须转到 `AH-MEA 1: no-adhoc-alert`。这里没有“当前须为 AH-MEA 2”的条件。注 4 说明已设置的整体紧急状态仍保留，用户可按需手动清除。 |

例如，客户端已进入整体紧急状态，再发临时组告警并收到 403：临时组告警回到 AH-MEA 1，不能顺手清掉整体紧急状态。反过来，到了 AH-MEA 3 也不能断言每个成员已收到告警。注 5 只说实现可随后按 §17.2.2.1.1 自动发起紧急组呼，不是这次 MESSAGE 已经建呼。1xx、3xx、超时及服务端分发不在本条的响应转换内。

已发告警要撤销，读[临时组告警撤销](adhoc-group-alert-cancellation.md)：发起权限不能代替撤销权限，撤销结果也不是凭 SIP 2xx 判断。

用户要改参与者条件时，读[条件修改的发送与接收](adhoc-group-alert-participant-criteria-client.md)：修改请求要标明 req-type，指定位置从必带变为可带。

发起请求到达 PF 后如何查发起身份和找 CF，见[PF 转发临时组告警](adhoc-group-alert-pf-forwarding.md)。

依据：[TS 24.379 V19.4.0 §12.1A.1.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=555)，印刷页 554–555。[结构化条件](adhoc-group-alert-origination.json)。
