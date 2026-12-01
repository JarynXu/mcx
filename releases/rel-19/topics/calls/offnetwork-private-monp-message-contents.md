# 离网 MCPTT 私呼：建呼、响铃、释放与取消紧急模式的消息字段

这里列出的 MONP 消息都由一个 UE 发给另一个 UE。SETUP REQUEST 请求建立离网私呼，ACCEPT 表示接受该请求，REJECT 表示拒绝该请求。下表只说明**消息已选定时**有哪些信息元素。M 为必带，O 为可选。

## 建呼请求和接受、拒绝

| 消息 | 必带（M） | 可选（O） |
| --- | --- | --- |
| `PRIVATE CALL SETUP REQUEST` | `Private call setup request message identity`；`Call identifier`；`Commencement mode`；`Call type`；`MCPTT user ID of the caller`；`MCPTT user ID of the callee`；`SDP offer`。 | `User location`。 |
| `PRIVATE CALL ACCEPT` | `Private call accept message identity`；`Call identifier`；`MCPTT user ID of the caller`；`MCPTT user ID of the callee`；`SDP answer`。 | 该表未列可选项。 |
| `PRIVATE CALL REJECT` | `Private call reject message identity`；`Call identifier`；`Reason`；`MCPTT user ID of the caller`；`MCPTT user ID of the callee`。 | 该表未列可选项。 |

三种消息都带呼叫标识，以及分列的主叫和被叫用户 ID。请求带 SDP offer，接受带 SDP answer，拒绝带 Reason。拒绝表不列 SDP。在这三张表里，起呼模式、呼叫类型和可选的位置字段只列在请求中。表中可选不说明哪个场景要带位置；Reason 必带也不说明填哪一种原因。

§15 用接受和拒绝解释两种应答的用途，不穷举发送条件。实际是否发应答、填什么值，按[自动控制](offnetwork-private-auto-control.md)、[手动应答](offnetwork-private-manual-answer.md)或[建立时媒体失败](offnetwork-private-setup-media-failure.md)的对应流程判断。收到或发出 ACCEPT 本身不证明媒体已送达或另一端已完成状态转换。承载与 SDP 内部规则另见[私呼 MONP 和 SDP](offnetwork-private-monp-and-sdp.md)。

依据：TS 24.379 V19.4.0 [§15.1.5.1，印刷页 605–606](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=606)、[§15.1.7.1，印刷页 606–607](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=607)、[§15.1.8.1，印刷页 607](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=608)。

## 响铃、接受确认和释放

这四种消息都必带 `Call identifier`、`MCPTT user ID of the caller` 和 `MCPTT user ID of the callee`，再加各自的消息标识，共四项。四张表都没有列出可选项，也没有列出 SDP 或 Reason。

| 消息 | 各自的消息标识（必带） | §15.1 的用途 |
| --- | --- | --- |
| `PRIVATE CALL RINGING` | `Private call ringing message identity` | 对 SETUP REQUEST 的自动应答，表示 UE 已向用户呈现来话通知，正在等待用户回应。 |
| `PRIVATE CALL RELEASE` | `Private call release message identity` | 用于结束进行中的私呼。 |
| `PRIVATE CALL RELEASE ACK` | `Private call release ack message identity` | 应答 RELEASE，表示发出 ACK 的 UE 已终止呼叫。 |
| `PRIVATE CALL ACCEPT ACK` | `Private call accept ack message identity` | 确认收到 ACCEPT。 |

RINGING 的“自动”描述这条应答，不表示每条 SETUP REQUEST 都会响铃。RELEASE 的用途也不穷举实际发送分支。两个 ACK 的字段形状相同，确认的事不同。RELEASE ACK 表示发送 ACK 的 UE 已终止呼叫；ACCEPT ACK 只确认收到 ACCEPT，不能用来判断媒体是否可用。仅凭任一 ACK，都不能确认任何一端的全部资源已清理。

要核发送时机和本地清理，查[手动应答](offnetwork-private-manual-answer.md)、[私呼释放](offnetwork-private-release.md)或[类型控制中的释放与 ACCEPT ACK](offnetwork-private-type-release-and-accept-ack.md)。

依据：TS 24.379 V19.4.0 [§15.1.6.1，印刷页 606](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=607)、[§15.1.9.1，印刷页 607–608](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=608)、[§15.1.10.1，印刷页 608](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=609)、[§15.1.11.1，印刷页 608](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=609)。

## 取消紧急模式及其确认

两种消息都由一个 UE 发给另一个 UE。每种都必带 `Call identifier`、`MCPTT user ID of the caller`、`MCPTT user ID of the callee`，以及各自的消息标识，共四项。两张表都未列出可选字段。

| 消息 | 各自的消息标识（必带） | §15.1 的用途 |
| --- | --- | --- |
| `PRIVATE CALL EMERGENCY CANCEL` | `Private call emergency cancel message identity` | 表示私呼的紧急模式结束。 |
| `PRIVATE CALL EMERGENCY CANCEL ACK` | `Private call emergency cancel ack message identity` | 确认收到 PRIVATE CALL EMERGENCY CANCEL。 |

CANCEL 表示结束的是紧急模式，不是释放私呼。ACK 确认收到取消消息，不是 RELEASE ACK，也不证明两端都已切回普通私呼或媒体已经可用。何时发送、标识怎么填、如何重试和处理 Q 状态，见[显式取消紧急模式](offnetwork-private-explicit-downgrade.md)。[TFP8 到期的隐式降级](offnetwork-private-implicit-downgrade.md)是另一条流程，不以这两种消息为前提。

依据：TS 24.379 V19.4.0 [§15.1.12.1、§15.1.13.1 及两张消息表，印刷页 609](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=610)。
