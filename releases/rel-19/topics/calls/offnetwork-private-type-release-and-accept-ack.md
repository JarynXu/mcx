# 离网 MCPTT 私呼：Q2 怎样处理呼叫释放，Q1 何时回 ACCEPT ACK？

**Q2 遇到用户挂断或收到释放消息，类型控制回到 Q0。Q1 中收到匹配的 ACCEPT，回 ACCEPT ACK，仍在 Q1。** 这里的 Q 是本机的呼叫类型控制；它和基本呼叫控制的 P 状态机并行，不能看见一个状态就断定另一个状态。依据 [TS 24.379 V19.4.0 §11.2.3.1，印刷页 528](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=529)。

## Q2：结束呼叫，清除本机保存的类型和优先级

本机处于 Q2（紧急私呼进行中），收到本机 MCPTT 用户释放呼叫的指示，**或**收到 `PRIVATE CALL RELEASE`，客户端须按 [§11.2.3.4.7，页 536](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=537) 处理：

1. 清除保存的当前呼叫类型。
2. TFP1（建呼请求重传）还在运行才停止它；停止 TFP8（隐式降级）。条款没有给停止 TFP8 加上“仍在运行”的条件。
3. 清除保存的 ProSe 每包优先级，进入 Q0（等待呼叫建立）。

普通私呼 Q1 的释放另见[自动模式的 Q1 清理](offnetwork-private-release.md#q1清理类型字段不等于基本控制已结束)和[手动模式的 Q1 清理](offnetwork-private-manual-answer.md#类型控制独立按q1入口清理)，不要套用 Q2 的停表动作。对比 [Q2 中 TFP8 到期后的隐式降级](offnetwork-private-implicit-downgrade.md)：到期不是挂断，类型控制转到 Q1，不是 Q0。

用户指示和收到 RELEASE 都不是“收到 RELEASE ACK”。Q0 说明本机类型控制已复位，不能证明媒体已终止、基本控制已发释放确认，或另一端也已结束。基本控制的释放应答要另查 P 的入口。

## Q1：匹配的建呼应答到了，就回 ACK

本机处于 Q1（普通私呼进行中），收到 `PRIVATE CALL ACCEPT`，且它是对 `PRIVATE CALL SETUP REQUEST` 的回应、呼叫标识相同。客户端须按 [§11.2.3.4.7A，页 536](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=537) 处理：

1. 按 §15.1.11 生成 `PRIVATE CALL ACCEPT ACK`，三个信息元素分别填本机保存的 **呼叫标识、主叫 MCPTT 用户 ID、被叫 MCPTT 用户 ID**。不是从这条 ACCEPT 临时抄这三个值。
2. 按 [§11.2.1.1.1 的共用 MONP 发送规则](offnetwork-private-monp-and-sdp.md)回送 ACK，**保持 Q1**。

该条的注说明，每次收到符合这个入口的 ACCEPT 都回 ACK，不用等 ACK 超时，也不因已经回过一次就跳过。这不是 `PRIVATE CALL RELEASE ACK`，不是进入 Q1 的动作，也不是初次建呼的基本控制步骤。初次建呼应答查 [P2 发起端和 Q0 类型控制](offnetwork-private-auto-control.md)；若此时处在紧急私呼 Q2，匹配的 ACCEPT 有自己的 [Q2 存应答、回 ACK、停表和媒体条件](offnetwork-private-q2-matching-accept.md)（[§11.2.3.4.5.3，页 532](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=533)），不能因为 §11.2.3.4.7A 只写 Q1 就断言 Q2 不回 ACK。

以上限于 Release 19 Stage 3 的本地状态、计时器与消息动作。收到不同呼叫标识的 ACCEPT 不满足本条条件；本页不判断它在其他分支如何处理。 只有确认当前 Q 对这条事件没有处理规则，才进入 [Q 的未规定事件兜底](offnetwork-private-type-unhandled-events.md)。
