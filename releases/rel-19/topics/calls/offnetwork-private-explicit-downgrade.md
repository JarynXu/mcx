# 离网 MCPTT 紧急私呼：主动取消紧急状态后，两端各怎么处理？

**请求端发出取消消息后就把本机类型改为普通私呼，进入 Q1，不等 ACK。** 它收到匹配的取消确认时，再按确认分支建立普通私呼的媒体、设置每包优先级。对端收到同呼叫的取消消息，在 Q1 或 Q2 都要回确认。这是 Release 19 Stage 3 离网私呼的**呼叫类型控制**，依据 TS 24.379 V19.4.0 [§11.2.3.4.6.1–.2，印刷页 534](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=535) 和 [§11.2.3.4.6.3–.5，印刷页 535](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=536)。

## 请求端：谁能取消，何时改类型

本机处在 Q2（紧急私呼进行中）。紧急私呼主叫提出取消，就满足 §11.2.3.4.6.1 的用户条件；若是该紧急私呼的被叫用户提出取消，还须在其用户配置（TS 24.483）中把 `/<x>/<x>/Common/PrivateCall/EmergencyCall/CancelPriority` 设为 `true`。该配置条件不套给主叫，也不套给下文收到取消消息的客户端。

1. 生成并发送 `PRIVATE CALL EMERGENCY CANCEL`。呼叫标识、主叫 MCPTT 用户 ID、被叫 MCPTT 用户 ID 均取本机保存值。按[共用 MONP 发送规则](offnetwork-private-monp-and-sdp.md)发送。
2. TFP1 正在运行才停止它；停止 TFP8。把取消重传计数器 CFP6 置为 1，再启动取消重传计时器 TFP6。
3. 把保存的当前呼叫类型设为 `PRIVATE CALL`，进入 Q1（普通私呼进行中）。初发分支未列媒体建立或每包优先级调整。

## 请求端：已在 Q1，按收到确认或计时到期分流

| Q1 的事件 | 本端必须执行的动作 | 条款 |
| --- | --- | --- |
| TFP6 到期，CFP6 **小于**上限 | 按相同的三个保存值生成并重发 `PRIVATE CALL EMERGENCY CANCEL`；CFP6 加 1，启动 TFP6，保持 Q1。 | §11.2.3.4.6.2 |
| 收到对 `PRIVATE CALL EMERGENCY CANCEL` 的 `PRIVATE CALL EMERGENCY CANCEL ACK`，呼叫标识相同 | TFP6 仍在运行才停止它；按已保存的 answer SDP 正文建立媒体会话，并把 ProSe 每包优先级设为 TS 24.483 所述 MCPTT 离网普通私呼对应的值，保持 Q1。 | §11.2.3.4.6.3 |
| TFP6 到期，CFP6 **等于**上限 | 清除保存的当前呼叫类型和 ProSe 每包优先级，进入 Q0（等待呼叫建立）。本分支未规定重发。 | §11.2.3.4.6.4 |

匹配的 ACK 分支不要求 TFP6 还在运行；“若在运行”只限制停表。仅看到 CFP6 到了上限，还不能提前执行失败分支，需等 TFP6 到期。§11.2.3.4.6.2 第 3 项印作「timer CFP6」；同一入口和表 C.2.2-1 把 CFP6 列为计数器，TFP6 才是与它对应的计时器。[表 C.2.2-1，页 719](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=720)和[TFP6 的取值表](offnetwork-private-timer-values.md)可用于查参数。附录 B.3.2 的到期栏称通知建呼失败，附录 C.2.2 的到限栏称通知紧急呼叫释放失败；不能把两种写法拼成 §11.2.3.4.6.4 的 Q 动作。

## 收到取消消息的一端：Q1 和 Q2 都要回应

本机在 Q1 或 Q2，收到同一呼叫标识的 `PRIVATE CALL EMERGENCY CANCEL`，按 §11.2.3.4.6.5 执行：

1. 生成并发送 `PRIVATE CALL EMERGENCY CANCEL ACK`。呼叫标识取本机保存值，主叫 MCPTT 用户 ID 取收到的 CANCEL 的主叫字段，被叫 MCPTT 用户 ID 填本机用户的 MCPTT ID。不要把 CANCEL 的三个字段全部照抄，也不要按“谁发了取消”重排主叫和被叫字段。
2. 若原处在 Q2，停止 TFP8。Q1 与 Q2 都须按已保存的 answer SDP 正文建立媒体会话，并把 ProSe 每包优先级设为 TS 24.483 所述 MCPTT 离网普通私呼对应的值。
3. 若原处在 Q2，进入 Q1，并把保存的当前呼叫类型设为 `PRIVATE CALL`。Q1 没有这一步的状态与类型改写要求；仍须回 ACK、建立媒体并设定每包优先级。

CANCEL 与取消 ACK 的消息定义见 [表 15.1.12.1-1、15.1.13.1-1，页 609](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=610)。该 ACK 用来确认收到 CANCEL，发送发生在接收端的建媒体动作之前；它不证明媒体包已经到达，也不证明另一端已经切换。

**另两个入口：**Q2 中 TFP8 自己到期，读[隐式降级](offnetwork-private-implicit-downgrade.md)；实际收到 `PRIVATE CALL RELEASE` 或本机用户要求结束通话，读[释放](offnetwork-private-type-release-and-accept-ack.md)。[§11.2.3.1，页 528](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=529) 规定 Q 与基本呼叫控制 P 并行。§11.2.3.4.6.4 只给本机 Q 的到期动作；若基本控制处在 P4，同一到期条件另有 [§11.2.2.4.5.9，页 527–528](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=528)。该 P4 分支的动作见[到限时从 P4 进入 P1](offnetwork-private-p4-emergency-no-response.md)。不能单凭 Q0 判定整通呼叫或媒体的状态。
