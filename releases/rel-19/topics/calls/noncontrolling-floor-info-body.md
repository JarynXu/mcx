# 非控制功能发话权 INFO：组标识、发言者和位置分别怎么填？

**已有组呼接入控制侧时，有发言者缓存就按 ACK 入口发话权 INFO；位置是这条 INFO 的附加正文。** 非控制 MCPTT 功能（NCF）发给控制 MCPTT 功能（CF）。同一套 INFO 构造规则由两个入口引用：

- **预安排组呼已在进行：** §10.1.1.5.2.3 收到本流程的 SIP ACK 后，若已缓存当前发言者信息，须[生成 INFO 并发送给 CF](ongoing-group-controller-invite.md)。
- **聊天组呼已在进行：** §10.1.2.5.1.3 的 ACK 第 1 步也是查当前发言者缓存。有缓存，须生成并发送；不是为新的聊天组呼另加一个 INFO 前置步骤。

## INFO 本身装什么

| 位置 | 填什么 |
| --- | --- |
| SIP 头 `Info-Package` | `g.3gpp.mcptt-floor-request`。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文 | `<mcptt-request-uri>` 填**临时 MCPTT 组 ID**，`<mcptt-calling-group-id>` 填**组成 MCPTT 组 ID**。前者是 XML 元素，不是 SIP 请求行的 Request-URI；后者是组，不是人。 |
| `application/vnd.3gpp.mcptt-floor-request+xml` 正文 | 该正文的 `Content-Disposition` 为 `Info-Package`。按每位当前发言者填话权数据。 |

第 3 步里的发言者数据包括话权类型 `<floor-type>`（`general` 或 `dual`）、获准发媒体客户端的 `<ssrc>`、实际 `<floor-priority>`、获准发媒体用户的 MCPTT ID（`<user-id>`）。`<track-info>` 放排队能力 `<queueing-capability>`、参与者类型 `<participant-type>` 和至少一个 `<floor-participant-reference>`，引用顺序按 TS 24.380 §8.2.3.13 的 Track Info。若有附加信息，还须填 `<floor-indicator>`。

## 何时必须加位置正文

第 4 步要求**三项都满足**：

1. NCF 已有该 MCPTT 客户端的位置信息（条文指向 §13.2.4）。
2. 该位置**没向 CF 发过，或与上次向 CF 发送时相比已变**。
3. **主叫 MCPTT 用户的 MCPTT ID** 对应配置，`<ruleset>` 中的 `<allow-location-info-when-talking>` 为 `true`。

满足时，须在同一份 INFO 附上 `application/vnd.3gpp.mcptt-location-info+xml`，其 `<location-info>` 根中含 `<Report>`。例如，步骤已经收到 ACK、也有发言者缓存，但位置上次已经发过且没变：该发的 INFO 仍须发，第 4 步没有要求再附位置。条文没有规定如何判定变化，也没把对端确认收到作为“已发送”的条件。

**别把话权数据中的 `<user-id>` 当作位置配置的查找键。** 第 3 步按发言者填话权数据，第 4 步写的是“该 MCPTT 客户端”的位置和“主叫 MCPTT 用户”的配置；这段未规定用哪个 SSRC 关联位置，也不能推出有几位发言者就有几份 Report。向 CF 发出 INFO 不等于收到了，也不等于 CF 已保存位置或授予话权。要判断实收后的两项标识检查和对 INFO 的 200，见[控制侧收包](partner-group-invite-ok-and-floor-info.md)。

**依据：**3GPP TS 24.379 V19.4.0。[§6.3.4.1.3，第 1–3 步起，印刷页 155](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=156)、[第 3 步续和第 4 步，页 156](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=157)；[预安排组呼入口，页 313](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=314)、[ACK 第 1 步，页 314](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=315)；[聊天组呼入口，页 353](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=354)、[ACK 第 1 步，页 354](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=355)。
