# 离网 MCPTT 广播组呼：TFB1、TFB2、TFB3 各设多少秒，从哪里取值？

三者都可配置，取 UE 初始配置中各自叶节点的值。例如，广播重传用的 `TFB2` 默认 **3 秒**，上限 **10 秒**；不能凭这两个数认定某台 UE 每 3 秒重传一次。

| 计时器及用途 | 默认值 | 最大值 | UE 初始配置中的叶节点 |
| --- | ---: | ---: | --- |
| `TFB1`（最大参与时长） | 300 秒 | 600 秒 | `/<x>/OffNetwork/Timers/TFB1` |
| `TFB2`（重传广播公告） | 3 秒 | 10 秒 | `/<x>/OffNetwork/Timers/TFB2` |
| `TFB3`（等待用户响应） | 30 秒 | 60 秒 | `/<x>/OffNetwork/Timers/TFB3` |

依据是 Rel‑19 Stage 3，TS 24.379 V19.4.0 [规范性附录 B §B.3.3 表 B.3.3-1，印刷页 716](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=717)。该表引用 TS 24.483 的 UE 初始配置；它没有列出最小值，也没有规定叶节点缺失或无效时怎样处理。

### 表中的启动、正常停止和到期分别指什么？

| 计时器 | 启动原因（表中概述） | 正常停止（表中概述） | 到期动作（表中概述） |
| --- | --- | --- | --- |
| `TFB1` | 广播组呼开始（终接 UE） | 收到 `GROUP CALL BROADCAST END` | 本端结束参与广播组呼 |
| `TFB2` | 广播组呼开始（发起 UE） | 广播组呼终止 | 发送 `GROUP CALL BROADCAST` |
| `TFB3` | 收到 `GROUP CALL BROADCAST`，且需要用户响应 | 收到用户响应 | 结束本端的来电提示 |

[附录 B §B.1，印刷页 708](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=709)说明这些表是计时器简表。**`TFB1` 不只在终接端启动。** 虽然表里只列出终接 UE 的启动原因，[§10.3.2.4.1 第 11 项，印刷页 410](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=411)还明确要求发起 UE 在 `B1` 收到本地用户发起指示后，按[发起流程](offnetwork-broadcast-start.md)启动 `TFB1`，随后进入 `B2`。

要判断一次实际事件，按角色、当前状态和事件选流程：发起 UE 在 `B2` 的 [`TFB2` 到期重传](offnetwork-broadcast-tfb2-retransmission.md)、终接 UE 在 `B3` 的[用户响应或等待到期](offnetwork-broadcast-b3-outcomes.md)、[收到匹配的公告或结束消息](offnetwork-broadcast-matching-messages.md)，以及[用户释放或 `TFB1` 到期](offnetwork-broadcast-user-release-and-duration-expiry.md)分别有自己的条件。`TFB3` 到期结束的是本端来电提示，不能据此判定整场广播结束。
