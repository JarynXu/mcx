# 离网 MCPTT 广播组呼：Call ID 匹配时，公告与结束消息各做什么？

**同 Call ID 的公告会重启 `TFB1`，不改变 `B2` 或 `B4`；同 Call ID 的结束消息令这两态返回 `B1`。** 等用户的 `B3` 收到匹配的结束消息也回 `B1`，但停止的是 `TFB3`。

这里读 **TS 24.379 V19.4.0，Rel‑19 Stage 3** 的离网广播组呼。按接收端的实际事件查表：终端已在所列状态，并实际收到对应消息；收到的 `Call identifier` 须与本端存的呼叫标识相同。四条入口明列这些条件，未加仅限某个收发角色或组 ID、发起者 ID 必须相等的守卫。这不代替其他接收校验。

| 本端实际收到 | 收件前状态 | 本条规定的本端动作 |
| --- | --- | --- |
| `GROUP CALL BROADCAST` | `B2`，已参与 | 重启 `TFB1`（最大时长），留在 `B2`。[§10.3.2.4.12，印刷页 413](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=414)。 |
| `GROUP CALL BROADCAST` | `B4`，状态名为 ignoring same call ID | 重启 `TFB1`，留在 `B4`。这里不重新加入，计时器仍须重启。[§10.3.2.4.10，印刷页 413](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=414)。 |
| `GROUP CALL BROADCAST END` | `B2` **或** `B4` | 释放媒体会话，停止 `TFB1`，清除已存呼叫标识；若话权控制仍在运行则停止，进入 `B1`。[§10.3.2.4.8，印刷页 412](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=413)。 |
| `GROUP CALL BROADCAST END` | `B3`，等用户动作 | 清除已存呼叫标识，停止 `TFB3`，进入 `B1`。本条没有列释放媒体、停止话权控制或停止 `TFB1` 的动作。[§10.3.2.4.13，印刷页 413](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=414)。 |

**在 `B4` 收到匹配的结束消息时，释放媒体仍是 §10.3.2.4.8 明列的动作。** 原文的“若在运行”只修饰停止话权控制，不修饰释放媒体。不能由此反推进入 `B4` 前一定建立过媒体；媒体不存在时的本地 API 行为也不是本条规定的。

查 `TFB1` 被刷新，先核本端收件和保存的标识，不能只看发起者有没有重发。发起端 `TFB2` 到期另见[重传公告](offnetwork-broadcast-tfb2-retransmission.md)（§10.3.2.4.9）；[本端 `TFB1` 到期或用户主动释放](offnetwork-broadcast-user-release-and-duration-expiry.md)另见 §10.3.2.4.6/.7/.11。这里只说明匹配消息的本地规定动作，不补不匹配时的处理、计时器竞态，也不据一端收到结束消息断定其他终端已退出。

若本端还未进入这些状态，查[发起与首次接收](offnetwork-broadcast-start.md)。若触发 `B3` 流程的是本地用户指示或等待计时到期，查[三种本地事件](offnetwork-broadcast-b3-outcomes.md)。若要查当前状态对实际事件没有处理规定的情况，见[兜底规则](offnetwork-broadcast-unhandled-events.md)。
