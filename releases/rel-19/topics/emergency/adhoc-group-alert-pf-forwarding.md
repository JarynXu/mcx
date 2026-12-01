# MCPTT 临时组告警：PF 怎样转给 CF，又怎样找到接收终端？

**发起侧 PF 查“谁发的”，终接侧 PF 查“发给谁”。** 前者从 SIP 头的公共用户身份（PUI）找发起者的 MCPTT ID；后者用 XML 正文的目标 MCPTT ID 找接收人的 PUI。临时组身份不能代替其中任何一个。

[§6.3.1.3 对两类通知的分类](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=102)都要求请求送往相应 PF 的公共服务身份（PSI），MCPTT 正文带 `adhoc-alert-ind`。按**收到请求的角色和走向**选条款，不按告警位是 `true` 还是 `false` 分方向。

| PF 收到什么 | 从哪里认人 | 何时回 404 |
| --- | --- | --- |
| 服务客户端发来的指定告警请求（§12.1A.2.1） | 取入站 `P-Asserted-Identity` 的 PUI，查发起用户的 MCPTT ID。绑定在业务授权时建立。 | 缺失**或已过期**：须回 404，`Warning` 的文本为 `141 user unknown to the participating function`，停止。 |
| 要转给接收终端的指定告警通知（§12.1A.2.2） | 取 MCPTT 正文 `mcptt-request-uri` 的目标 MCPTT ID，查接收用户的 PUI。 | 无绑定须回 404。本条没有单列“过期”或要求 Warning 141。 |

查绑定之前，两侧都可因资源不足而无法处理或有拥塞风险时回 500，可带 `Retry-After`，拒绝后停止处理。紧急指示或告警指示为 `true` 时，发起侧的注 1 允许按本地策略接收，终接侧的注 1 把选择办法留在规范范围外。两处都不是必须放行。

## 发起侧：从客户端转给 CF

发起 PF 按**发起用户的 MCPTT ID** 确定其临时组紧急告警服务对应的 CF PSI。规范没有规定查找 PSI 的办法。向 CF 新建 SIP MESSAGE 时，**请求行 `Request-URI` 写 CF 的 PSI；出站 `P-Asserted-Identity` 写发起 PF 自己的 PSI**。生成按 TS 24.229 和 RFC 3428，发送按 TS 24.229。

须复制收到的 `application/vnd.3gpp.mcptt-info+xml` 正文，再按这些字段处理：

- `call-participants-criterias`：可按本地策略修改。
- `functional-alias-URI`：收到该字段时才核别名状态。已激活就保留收到的值，否则出站不带。
- `mcptt-calling-user-id`：用查绑定得到的发起者 MCPTT ID。

入站请求含附录 F.3 的 `application/vnd.3gpp.mcptt-location-info+xml` 正文时，PF 须复制这份独立的位置正文。没有收到时，本条没有要求 PF 自行补位置；这与[发起终端生成告警时的带位置规则](adhoc-group-alert-origination.md)是两个步骤。

收到转给 CF 的请求的 SIP 2xx 时，响应段要求 PF **另生成并发给原终端 SIP 200 (OK)**，`P-Asserted-Identity` 写 PF PSI。[原文这一段回指第 10 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=561)，第 10 项其实只写复制位置，第 12 项才是发送。不把这处编号差异读成“没有位置就不回 200”。本条也没像[条件修改的发起侧](adhoc-group-alert-participant-criteria-pf.md)另列 4xx、5xx 或 6xx 的转发步骤。

CF 怎样检查发起权限、何时回原请求 200 或另发收件通知，见[CF 发起准入](adhoc-group-alert-initial-authorization-cf.md)。

## 终接侧：收到告警通知后转给目标客户端

取得目标 PUI 后，终接 PF 须复制收到的 MCPTT 信息正文，按 [§6.3.2.2.11](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=126) 生成新的 MESSAGE，并按 TS 24.229 发送：

- `Request-URI` 写**目标用户的 PUI**，不写原来收请求的 PF PSI；`P-Asserted-Identity` 写**终接 PF 的 PSI**。
- 入站有 `Accept-Contact` 或 `Reject-Contact` 时，出站须带上所收这些头及其特征标签、值和参数。

构造条款还引用 [§6.3.2.2.9](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=126)。它只在相应正文存在于入站且尚未复制时补相应正文；资源列表也按此条件复制。其中首次复制 MCPTT 信息的分支明确不复制 `MKFC-GKTP`。不要从这里断定已经复制的字段如何完成全部安全处理。位置正文的判断也不能照搬发起侧：所引条款的入站检查写 `application/vnd.3gpp.location-info+xml`，实际复制对象写 `application/vnd.3gpp.mcptt-location-info+xml`。V19.4.0 没有在这段把两个名称写成同一个。

终接 PF 收到向终端发出这条 MESSAGE 的 2xx，**按 TS 24.229 处理**。这里没另写让 PF 新建 200 发给 CF，也没把这次 2xx 当成给发起者的收件结果。终端收到通知后如何显示和处理，见[客户端处理告警通知](adhoc-group-alert-notification-client.md)。

**给发起者的收件结果另查。** 带 `adhoc-alert-ind-rcvd` 的结果 MESSAGE 由[终接 PF 转给原告警发起客户端](adhoc-group-alert-delivery-report-pf.md)，见 [§12.1A.2.3](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=562)；改参与者条件则走[条件修改和结果转发](adhoc-group-alert-participant-criteria-pf.md)。两种都不是发起事务的 200，也不能拿同一条 200 证明全组已收件。

依据：3GPP TS 24.379 V19.4.0，[§12.1A.2.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=560)（印刷页 559–560），[§12.1A.2.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=561)（印刷页 560–561）。[结构化条件](adhoc-group-alert-pf-forwarding.json)。
