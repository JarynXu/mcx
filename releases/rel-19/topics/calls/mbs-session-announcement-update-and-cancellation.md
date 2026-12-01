# MCPTT 5G MBS：更新和撤销公告时，哪些值不能改？

参与 MCPTT 功能（PF）用 [MBS 公告 SIP MESSAGE](mbs-initial-session-announcement.md) 更新或撤销已经发出的公告。**两种操作都保留原公告项的标识。** 5G 块保留 `mbs-session-id`（MBS 会话 ID）；与 LTE eMBMS 共存时，4G 块保留 `TMGI`。不能用更新替公告项换号。

§14B.2.2.3 和 §14B.2.2.4 按信息块引用旧步骤：5G 块按 §L.3.4 把 4G MBMS 术语读成 5G MBS 术语，LTE eMBMS 块则直接用 §14.2.2.3 或 §14.2.2.4。**复用步骤不等于换回 4G 正文。** 5G 公告沿用其 MBS usage-info 正文；共存时其中的 LTE 块仍使用 4G 字段。

## 更新：服务区可改，频率、GPMS 和 SDP 有原值约束

| 检查项 | 引用的更新规则 |
| --- | --- |
| 服务区列表 | 必须带列表，可沿用或更新。 |
| 频率 | 旧公告带过频率时，必须带同一值。 |
| GPMS 和 SDP | 引用步骤要求 GPMS 和 `application/sdp` 正文与**初始公告**相同。5G 首次公告按通用子信道条件带 GPMS；引用未给初始公告没有 GPMS 时可代用的值。 |
| 4G QCI 与暂停报告 | LTE eMBMS 块须带原值或新值的 `QCI`，可带原值或新值的 `report-suspension`。 |

§L.3.4 有暂停与撤公告的术语对应，但没把 `report-suspension` 指定为 5G 的撤公告确认字段，也没有给 `QCI` 指定 5G XML 对应项。§F.2A.2 的两个块中，只有 LTE 类型声明这两个字段；不能把它们照搬到 5G 块，或补一个 `5QI` 元素。

## 撤销：逐项去掉服务区，再判断整份正文

撤销项保留原标识，但**不得带服务区列表**。按其信息块区分：5G 是 `mbs-service-areas`，4G 是 `mbms-service-areas`。这是撤销项自身的规则。

只有当**整份 usage-info 正文都是撤销项**时，引用的撤销规则才要求去掉 GPMS 和 `application/sdp` 正文。消息还含新建或更新项时，不因一个撤销项就删掉 GPMS 或 SDP；新建和更新项仍按各自规则构造。一般过程允许混合，也说明新公告未提到的旧项不会被隐式撤销；新公告若带 SDP，其整体替换说明不改变更新必须带初始 SDP 的要求。流程与 XSD 的公告项数量差异见[初始公告](mbs-initial-session-announcement.md)。

本页只说明 PF 怎么发公告。发送不证明客户端已处理、已确认或停止接收。[LTE 公告和监听反馈](mbms-announcement-listening-feedback.md)另有接收侧边界。未定义混合更新的原子性或回滚。

查 PF 收到客户端的[监听或撤公告状态](mbs-listening-and-de-announcement-reception.md)时如何判断，走接收侧 §14B.2.3。

查客户端收到消息后怎样[存储、替换或丢弃公告](mbs-session-announcement-reception.md)，见接收侧 §14B.3.2。

依据：TS 24.379 V19.4.0 [§14B.2.2.1，印刷页 597](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=598)、[§14B.2.2.3–.4，印刷页 598](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=599)；[§14.2.2.1，印刷页 583](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=584)、[§14.2.2.3–.4，印刷页 585–586](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=587)；[§L.3.4，印刷页 814–815](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=815)；[§F.2A.2，印刷页 737](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=738)。[结构化记录](mbs-session-announcement-update-and-cancellation.json)
