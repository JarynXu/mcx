# MCPTT 5G MBS：客户端何时上报正在监听或未在监听？

§14B.3.3.1 给出两个 `listening` 入口和三个 `not-listening` 入口。任一个完整入口成立就须报告；同一入口内的条件要同时满足。

| 上报 | 触发条件 |
| --- | --- |
| `listening`：收到组到会话流映射 | 客户端在**通用 MBS 信道**收到 `Map Group To Session Stream`，参加该消息标识的**组会话**，且尚未报 `listening`。 |
| `listening`：进入有流可用的服务区 | 客户端收到 [§14B.3.2 公告](mbs-session-announcement-reception.md)，进入有特定 MBS 会话流可用的 MBS 服务区，且无线条件良好。**对组播 MBS 会话**，还须已按 §14B.3.5 发出 [UE session join 通知](mbs-multicast-reception-intention.md)。 |
| `not-listening`：进行中会话的公告被撤销 | 客户端收到 §14B.3.2 公告，其中撤销项的 **MBS 会话 ID** 与进行中的会话里从 `Map Group To Session Stream` 收到的 ID 相同，且尚未报 `not-listening`。 |
| `not-listening`：未参加进行中的会话，相关公告被撤销 | 客户端收到 §14B.3.2 公告，其中含撤销项。客户端未参加进行中的会话，曾因该公告项的**通用 MBS 子信道可用**而报过 `listening`，且尚未报 `not-listening`。 |
| `not-listening`：MBS 会话无线条件差 | 客户端遭遇该 MBS 会话的差无线条件。 |

映射入口检查客户端是否参加消息标识的组会话；进行中会话的撤销入口比较 MBS 会话 ID。进入服务区的入口没有“尚未报 `listening`”条件。无线条件差的入口没有另列撤销、曾报 `listening` 或尚未报 `not-listening` 的条件。条款未规定无线阈值或通用重发规则。

## 监听报告怎样构造

要报监听状态时，客户端须按 §14B.3.3.2 首段构造 **SIP MESSAGE**：使用 §14.3.3.2 的 **MBMS 承载监听状态**流程，按 §L.3.4 映射术语。这里不回引旧 MBMS 的暂停报告，也不补写本段没有展开的字段。发出加入通知或监听报告，不证明无线加入、PF 已接收报告或媒体已送达。

[PF 怎样处理监听报告](mbs-listening-and-de-announcement-reception.md)和[客户端何时上报撤公告](mbs-de-announcement-client-report.md)是不同流程。

依据：TS 24.379 V19.4.0 [§14B.3.3.1，印刷页 600–601](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=601)、[§14B.3.3.2 首段，页 602](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=603)、[§14.3.3.2 监听构造，页 591–592](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=592)、[§L.3.4，页 814–815](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=815)。[结构化记录](mbs-listening-status-client-report.json)
