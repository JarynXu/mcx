# 离网 MCPTT 私呼：SETUP REQUEST、ACCEPT、REJECT 各带什么？

这三种 MONP 消息都是一个 UE 发给另一个 UE。SETUP REQUEST 请求建立离网私呼，ACCEPT 表示接受该请求，REJECT 表示拒绝该请求。下表只说明**消息已选定时**有哪些信息元素。M 为必带，O 为可选。

| 消息 | 必带（M） | 可选（O） |
| --- | --- | --- |
| `PRIVATE CALL SETUP REQUEST` | `Private call setup request message identity`；`Call identifier`；`Commencement mode`；`Call type`；`MCPTT user ID of the caller`；`MCPTT user ID of the callee`；`SDP offer`。 | `User location`。 |
| `PRIVATE CALL ACCEPT` | `Private call accept message identity`；`Call identifier`；`MCPTT user ID of the caller`；`MCPTT user ID of the callee`；`SDP answer`。 | 该表未列可选项。 |
| `PRIVATE CALL REJECT` | `Private call reject message identity`；`Call identifier`；`Reason`；`MCPTT user ID of the caller`；`MCPTT user ID of the callee`。 | 该表未列可选项。 |

三种消息都带呼叫标识，以及分列的主叫和被叫用户 ID。请求带 SDP offer，接受带 SDP answer，拒绝带 Reason。拒绝表不列 SDP。在这三张表里，起呼模式、呼叫类型和可选的位置字段只列在请求中。表中可选不说明哪个场景要带位置；Reason 必带也不说明填哪一种原因。

§15 用接受和拒绝解释两种应答的用途，不穷举发送条件。实际是否发应答、填什么值，按[自动控制](offnetwork-private-auto-control.md)、[手动应答](offnetwork-private-manual-answer.md)或[建立时媒体失败](offnetwork-private-setup-media-failure.md)的对应流程判断。收到或发出 ACCEPT 本身不证明媒体已送达或另一端已完成状态转换。RINGING 是 §15.1.6 的另一种消息，本页不列其字段。承载与 SDP 内部规则另见[私呼 MONP 和 SDP](offnetwork-private-monp-and-sdp.md)。

依据：TS 24.379 V19.4.0 [§15.1.5.1，印刷页 605–606](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=606)、[§15.1.7.1，印刷页 606–607](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=607)、[§15.1.8.1，印刷页 607](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=608)。
