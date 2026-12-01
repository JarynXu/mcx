# MCPTT 离网组紧急告警：何时首发，TFE2 到期重发哪一组？

**首发看本组的 `E1`、用户的发送指示和两项配置；重发看本组的 `E2` 和 `TFE2` 到期。** 首发和每次重发都生成 `GROUP EMERGENCY ALERT`。重发用当前已存的组 ID，不是重新取当前界面选中的组。[§12.2.2.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=570)规定每个 MCPTT 组有自己的告警状态机；[状态图](offnetwork-group-alert-state-machine.md)区分本 UE 发告警与收到他人的告警。

## 首发：两个配置都是真，才能走这条发起分支

客户端处于 **`E1: Not in emergency state`**，用户要求给指定 MCPTT 组 ID 发紧急告警，且下列两个配置项值均为 `true`：

- 用户档：`/<x>/<x>/Common/MCPTTGroupCall/EmergencyAlert/Authorised`。
- 组配置：`/<x>/<x>/Common/AllowedEmergencyAlert`。

单有其中一个不满足本条；这里记录 TS 24.379 引用 TS 24.483 时所写的路径，不把它当成对配置文档及默认值的另行验证。满足入口后，客户端先把**已存紧急状态置为 true**，再把**已存 MCPTT 组 ID**设为用户指定的组。客户端随后生成并发送告警，启动发起端重传定时器 `TFE2`，进入 **`E2: Emergency state`**。依据：[§12.2.3.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=570)，印刷页 569–570。

## 首发和重发各怎样组包？

| 消息里的 IE（信息元素） | 取自哪里 |
| --- | --- |
| `MCPTT group ID` | **已存的 MCPTT 组 ID**。首发先存本次用户指定的组；重发仍从已存组 ID 读取。 |
| `Originating MCPTT user ID` | 本客户端自己的 MCPTT 用户 ID。 |
| `Organization name` | 本客户端自己的组织名称。 |
| 位置 | **有位置请求时，可以**填客户端的当前位置。不是必带，重发也没有要求复用首发位置。 |

两支都引用 §15.1.16；[表 15.1.16.1-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=612)还列有必带的消息类型标识，位置这一项名为 `User location`，是可选 IE。§12.2.3.1 的首发写 `User location IE`，§12.2.3.2 的重发写 `Location IE`；两处引用的是同一消息格式，不由措辞差异另造一个位置字段。

两支都按 [§10.2.1.1.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=382) 发送：整个 MONP 消息作为 UDP 负载，发往该 MCPTT 组的组播 IP 地址，端口 **8809**，IP TTL 为 **255**。这是离网 UE 间的 MONP 告警，不是发给 PF/CF 的 SIP MESSAGE，也不建立组通话。

## TFE2 到期：重新生成，发送，仍留在 E2

客户端仍在 `E2` 且本端 `TFE2` 到期，须按上表**重新生成**一条 `GROUP EMERGENCY ALERT` 并发送，再启动 `TFE2`，**保持 E2**。例如，甲为 A 组首发，当这次告警的 `TFE2` 到期时，重发写它保存的 A 组 ID；若在有位置请求的条件下填位置，填的是那时的当前位置，不能认定此次重发逐字节等于首发。[§12.2.3.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=571)，印刷页 570。

两条流程没规定等待或收到 ACK 如何改变重发，也没给重发次数上限。定时器数值见[表 B.3.4-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=718)，各自的起停和配置路径见[TFE1 和 TFE2 对照](offnetwork-group-alert-implicit-cancellation-and-timers.md)；计时上限不是次数上限。是否有终接 UE 实际收到、终接侧的 `TFE1` 如何处理，见[终接端收件](offnetwork-group-alert-reception.md)；怎样撤销另查[显式撤销](offnetwork-group-alert-explicit-cancellation.md)。这些不能由发起端发送及 E2 状态推出。不要用[离网 MCData 组告警](../mcdata/offnetwork-group-alert-lifecycle.md)或[在网临时组告警](adhoc-group-alert-initial-authorization-cf.md)代答这里的 MCPTT 分支。

依据：3GPP TS 24.379 V19.4.0，[§12.2.3.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=570)和[§12.2.3.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=571)，印刷页 569–570；同版消息格式及传输见正文。[结构化条件](offnetwork-group-alert-origination-and-retransmission.json)。
