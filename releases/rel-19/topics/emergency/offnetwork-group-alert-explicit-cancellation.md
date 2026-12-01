# MCPTT 离网组紧急告警：谁发撤销，接收端清哪条记录？

**发起端撤自己的告警，停本端的 `TFE2`，从 `E2` 回到 `E1`。接收端收到撤销，清的是所指用户的名单记录和关联 `TFE1`，本端仍留在原状态。** 这是离网 MCPTT 按组运行的告警状态机，不是用 SIP 撤销在网告警，也不表示组呼结束。

## 发起端：用户要求撤销，且用户档允许

按 [§12.2.3.5](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=572)，本组处于 `E2: Emergency state`，用户指示撤销紧急告警，而且用户档 `/<x>/<x>/Common/MCPTTGroupCall/EmergencyAlert/Cancel` 的值为 `true`，才进入本条。路径保留 TS 24.379 引用 TS 24.483 时的写法；这里没有另行验证配置文档或默认值。

1. 把已存紧急状态设为 `false`。
2. 按 §15.1.18 生成 `GROUP EMERGENCY ALERT CANCEL`。`MCPTT group ID` 填**已存**组 ID；`Originating MCPTT user ID` 和 `Sending MCPTT user ID` 都填**自己的** MCPTT 用户 ID。
3. 按 §10.2.1.1.1 发送，停止**本端 `TFE2`**，进入 `E1: Not in emergency state`。本条没有列等待另一端 ACK 的条件；发出撤销不证明远端都已清记录。

## 接收端：收到 CANCEL，且该发起者已在名单

按 [§12.2.3.6](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=572)，客户端在 `E1` 或 `E2` 收到 `GROUP EMERGENCY ALERT CANCEL`，用该报文的 **`Originating MCPTT user ID`** 查紧急用户名单；已存该 ID 才进入这段。先从名单移除该用户 ID 和关联位置。然后按 §15.1.19 生成 `GROUP EMERGENCY ALERT CANCEL ACK`：

| ACK 的 IE（信息元素） | V19.4.0 写的来源 |
| --- | --- |
| `MCPTT group ID` | 入站 **`GROUP EMERGENCY ALERT CANCEL`** 的组 ID。 |
| `Sending MCPTT user ID` | **回 ACK 的本客户端**自己的 MCPTT 用户 ID。 |
| `Originating MCPTT user ID` | 第 2(c) 项写 **收到的 `GROUP EMERGENCY ALERT`** 的发起用户 ID，没有写 `CANCEL`。 |

第 2(c) 项与本条入口及第 2(a) 项的报文名不同。不能把第 2(c) 项改成“从入站 CANCEL 取”，也不能补写“客户端必须留存某条先前 ALERT”或新的配对条件。消息表列了这个 IE，并未解开取值来源的差异。

接收端须按 §10.2.1.1.1 发出 `CANCEL ACK`，停止这个用户关联的 **`TFE1`**，保持本端 `E1` 或 `E2`。例如本端已因自己的告警处在 `E2`，收到名单中另一用户的撤销，并不会让本端退出 `E2` 或停止自己的 `TFE2`。若该发起者不在名单，本条没给 ACK 或清理动作，不据此补全其他分支。

**两个报文都是 UE 发往其他 UE 的 MONP 消息。** [表 15.1.18.1-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=612)和[表 15.1.19.1-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=613)各有必带的消息类型标识、组 ID 和两个用户 ID。两条流程都引用[§10.2.1.1.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=382)：整个 MONP 消息作 UDP 负载，发往该组的组播 IP，目的端口 `8809`，IP TTL 为 `255`。

区别于[收到告警或重发告警](offnetwork-group-alert-reception.md)，本页处理的是撤销报文；区别于[§12.2.3.7 隐式撤销](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=572)，第 .6 项的入口是收 CANCEL，不是本地 [TFE1 到期](offnetwork-group-alert-implicit-cancellation-and-timers.md)。发起时如何保存组 ID、何时启动 `TFE2`，见[首发和重发](offnetwork-group-alert-origination-and-retransmission.md)。

依据：3GPP TS 24.379 V19.4.0，[§12.2.3.5–.6](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=572)，印刷页 571；构造与传输依上文同版条款。[结构化条件](offnetwork-group-alert-explicit-cancellation.json)。
