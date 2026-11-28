# IWF ad hoc 组呼建呼：请求优先级、主叫信息和 LMR 附加数据

**请求的应用优先级不是话权优先级；应答里的 LMR 附加数据也不是建呼结果。** 本页只查 TS 23.283 V19.5.0（Rel‑19 Stage 2）IWF‑1 上的两张 ad hoc 组呼建呼表。已辨明是请求就读 §10.17.2.2，是应答就读 §10.17.2.3；两类信息流都可在 IWF 与 MCPTT server 之间双向发送。§10.17.2.3 标题和表写 **response**，表前一句却写 **request**，不因此增补另一种请求。只查一个字段或已辨明的一条消息，不必先确定哪一侧起呼、怎样选人或是否已经应答。其他参考点是 TS 23.379 [7] 的回指，不从这里补原生消息。[§10.17.2.1–.3，印刷页 181–183（PDF 第 182–184 页）](https://www.etsi.org/deliver/etsi_ts/123200_123299/123283/19.05.00_60/ts_123283v190500p.pdf#page=182)。

## Requested priority 是哪一种优先级？

**是这通 ad hoc 组呼请求的应用优先级。** 请求表 .2-1 把它列为可选（O），应答表 .3-1 没有这一行。只看到请求值，不能说 server 已采用它；应答没回这个值，也不能据此判拒绝。表没规定优先级值域、缺项默认或生效方式。

它不是 [IWF Floor Request](floor-signals.md) 的 **Floor priority**，也不是广播、迫近危险或紧急类别指示。NOTE 2 的「使用时三项只带一种」针对那三种指示，不是说带了一种就不能再有 Requested priority。即使只观察到一个类别指示，也要另查实际话权和优先级，不把字段当作已生效的状态。[表 10.17.2.2-1 及 NOTE 2，印刷页 182](https://www.etsi.org/deliver/etsi_ts/123200_123299/123283/19.05.00_60/ts_123283v190500p.pdf#page=183)；[表 10.5.2.2-1 对照，印刷页 103](https://www.etsi.org/deliver/etsi_ts/123200_123299/123283/19.05.00_60/ts_123283v190500p.pdf#page=104)。

## 主叫别名、位置和选人条件分别指什么？

| 可选项 | 按这两张表怎么读？ |
| --- | --- |
| **Functional alias** | 请求和应答各有一行，都是**主叫**的功能别名。不拿它替代必带的主叫 MCPTT ID，也不拿请求里另一行可选的被邀者 MCPTT ID 当成主叫别名。应答有别名，不证明请求带过同一值、别名已激活或主叫身份已经核验。 |
| **Location information** | 请求表写**主叫位置**，应答表未列。不是被邀人的位置，也不是选人范围。表把位置和 **Criteria for determining the participants** 分开；后者可以用区域作为选人条件。主叫位置即使落在该区域，也不能由位置字段认定这次按区域选人；原文没把两项设成互斥或绑定。 |

[表 10.17.2.2-1 和 .3-1，印刷页 182–183](https://www.etsi.org/deliver/etsi_ts/123200_123299/123283/19.05.00_60/ts_123283v190500p.pdf#page=183)。是否实际选择了某人、取得位置或有权转发，另核对应行为，不靠字段名判断。

## 应答失败时，LMR 附加数据还能按自己的表注读吗？

**能。** 两表的 **Additional application specific data** 各标 O。.2 NOTE 4 和 .3 的 NOTE 都说，LMR 系统使用这类应用层数据时可携带；GSM‑R 的 UUI 是例，原文只指向 ETSI TS 103 389 [10] 和 TS 102 610 [11]。不把这一条件读成用了就必带，也不要求请求和应答同时携带或回显同一内容。字段出现不证明系统是 GSM‑R、数据已使用或目标已实收；缺字段也不排除 LMR 支持这类数据。

.3 中「Result 为 success 时出现」写在 **SDP answer** 一行，不是附加数据的条件。比如只看到一条已辨明的建呼应答，报告 failure 且带应用专用数据，不能只因 failure 就判附加数据这一项不符，也不能拿附加数据推翻 Result。要判该笔的其他条件、真实缺项、对应请求或实收，再查相应的数据、完整报文、配对或收件证据。[请求 NOTE 4、应答表及 NOTE，印刷页 182–183](https://www.etsi.org/deliver/etsi_ts/123200_123299/123283/19.05.00_60/ts_123283v190500p.pdf#page=184)。

[释放表 .4/.5](adhoc-group-release.md#iwf-1-的字段不能随方向反用)也有同名附加数据项；不能按它选建呼或释放、补释放应答方向，或读出 UUI 内容和编码。要查过程，再按真实首请求和输入找[MCPTT 给条件](adhoc-group-criteria-mcptt-origin.md)、[IWF 代 LMR 给条件](adhoc-group-criteria-lmr-origin.md)或[MCPTT 给显式名单](adhoc-group-explicit-list-mcptt-origin.md)。本页不判成员是否接受、建呼结果如何汇总或媒体是否已通。[结构化知识](adhoc-group-setup-options.json)。
