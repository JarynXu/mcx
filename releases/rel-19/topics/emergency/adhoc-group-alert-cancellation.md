# MCPTT 临时组紧急告警：谁能撤销，什么消息才会改变客户端状态？

**能发起，不等于能撤销；收到 SIP 2xx，也不等于本地告警已清除。** 撤销临时组紧急告警时，客户端先查发起这次撤销的用户有没有权限，再分清撤的是谁的告警、收到的是哪一种消息。

## 查谁的权限

用户要求撤销时，按**提出撤销请求的用户**的 MCPTT ID 查其用户配置档。只有 `ruleset/rule/actions/allow-cancel-adhoc-group-emergency-alert` 为 `true` 时才获准撤销；即使告警是本人发起的，发起权限也不能代替这项权限（注 2）。不获准时，客户端**宜**提示用户不能撤销，且**必须**跳过后续步骤。见 [§6.2.8.1.19 的撤销分支](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=86)，印刷页 85。这里查的不是“进行中的组紧急状态”撤销规则。

## 获准后，给谁发，正文写谁

客户端依 TS 24.229 与 RFC 3428 生成 SIP MESSAGE，按 TS 24.229 发送；注 1 假定它在对话外。举例：甲撤销乙发起的告警，临时组为 G。

| 请求的位置 | 应当填什么 |
| --- | --- |
| SIP 请求行 `Request-URI` | 服务甲的参与 MCPTT 功能（PF）的公共服务身份 PSI。路由目标不是 G，也不是乙。 |
| MCPTT 正文 `mcptt-request-uri` | 临时组身份 G，撤销请求**须带**。同一层的 `mcptt-client-id` 写甲发起此次撤销的客户端 ID；`anyExt/adhoc-alert-ind` 须为 `false`。 |
| MCPTT 正文 `originated-by` | 撤的是**另一用户**发起的告警，须填乙的 MCPTT ID。它不代替甲的客户端 ID。 |
| SIP `P-Preferred-Identity` | **可**用这个头携发起者的公共用户身份；它不是正文里的 `originated-by`。 |

服务标识是另两项必带的头：`P-Preferred-Service` 带 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；`Accept-Contact` 以 `g.3gpp.icsi-ref` 携同一 ICSI，带 `require`、`explicit` 两个头参数。正文类型是 `application/vnd.3gpp.mcptt-info+xml`，表中正文路径从 `mcpttinfo/mcptt-Params` 起算。客户端需要携带已激活的功能别名时，在 `anyExt/functional-alias-URI` 写所用别名的 URI（注 1A 引 §9A.2.1.3）；用户要求附加信息时，在 `anyExt/adhoc-additional-information` 写用户给的值。

**撤销要带位置吗？** [本条第 5 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=557)是 `void`，没有沿用[临时组告警发起的第 5 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=556)按 §6.2.9.1 携带指定位置的要求。这不是禁止携带位置。[普通组告警撤销的第 5 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=540)只在用户一并请求且获准撤销进行中的组紧急状态时，才要求它的请求带 `emergency-ind=false`。不要把那个字段照搬到本撤销过程。

**发出前的本地状态：** 第 4(f) 项直接写置为 `AH-MEA 4: adhoc-emergency-alert-cancel-pending`，不是往 XML 填一项状态。第 7 项又写，不含 `originated-by` 时必须置同一状态。第 4(f) 项没有后面这个条件，所以不能倒推“代别人撤销时一定不进入待撤销态”。

## 发出以后，什么消息会改本地状态

以下三行都要求**已发撤销请求不含 `originated-by`**。前两行收的是另一个 SIP MESSAGE：其 MCPTT 正文须有 `adhoc-alert-ind-rcvd=true`，且 `mcptt-client-id` 须与已发请求的客户端 ID 匹配。`adhoc-alert-ind-rcvd` 不是表中决定结果的 `adhoc-alert-ind`。

| 客户端收到什么 | 原文要求的前态 | 必须怎样变 |
| --- | --- | --- |
| 匹配的 MESSAGE，`adhoc-alert-ind=false` | **`MEA 4: Emergency-alert-cancel-pending`**（原文字样） | 临时组告警转 `AH-MEA 1: no-adhoc-alert`；整体 MCPTT emergency state 若未清除，也要清除。 |
| 匹配的 MESSAGE，`adhoc-alert-ind=true` | `AH-MEA 4: adhoc-emergency-alert-cancel-pending` | 临时组告警回 `AH-MEA 3: adhoc-emergency-alert-initiated`。此分支未要求清除整体紧急状态。 |
| 对已发请求的 SIP 4xx、5xx 或 6xx；错误响应正文在 `mcpttinfo/mcptt-Params/anyExt/adhoc-alert-ind` 明示 `true`，或响应没有带 `adhoc-alert-ind` 的 MCPTT 正文 | `AH-MEA 4: adhoc-emergency-alert-cancel-pending` | 临时组告警回 `AH-MEA 3: adhoc-emergency-alert-initiated`。错误正文若明示 `false`，不等于没有该元素；这两个错误分支不覆盖它。 |

第一行原文写 `MEA 4`，发出时与后两行写 `AH-MEA 4`，后面的状态名也不同。这里保留 V19.4.0 的差异，不替标准认定两个标签等价。再看甲替乙撤销的例子：已发请求带 `originated-by`，所以不能用表中的三行判定甲自己的状态被清除；这也不等于网络拒绝了甲的请求。本条没有给单独的 SIP 2xx 或超时指定同样的状态转换。

带 `adhoc-alert-ind-rcvd` 的报告如何经终接 PF 发往原告警发起者，见[送达报告转发](adhoc-group-alert-delivery-report-pf.md)；PF 的转发条件与上表的客户端匹配条件不同。

要分清撤销请求到了服务器以后查哪个用户档、回 403 还是发收件消息，见[CF 受理撤销](adhoc-group-alert-cancellation-cf.md)。

收的是临时组告警通知，而不是查自己发出的撤销请求结果？读[接收通知时的显示、状态与回复](adhoc-group-alert-notification-client.md)（§12.1A.1.3）。

依据：[TS 24.379 V19.4.0 §12.1A.1.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=556)，印刷页 555–557；[结构化条件](adhoc-group-alert-cancellation.json)。比较：[临时组告警的发起](adhoc-group-alert-origination.md)、[非临时组的独立告警撤销](standalone-alert-cancellation.md)。
