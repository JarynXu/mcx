# 离网 MCPTT 私呼：通话中收到紧急升级请求，怎样回 ACCEPT？

**同一通离网私呼中，无论本机原先是普通私呼（Q1）还是紧急私呼（Q2），只要收到匹配的紧急建呼请求，且请求声明的媒体会话能建立，本机都须生成并回送 ACCEPT。** 不同的是：原在 Q1 才要改优先级、处理计时器并转入 Q2；原在 Q2 回完仍在 Q2。

这里看的是**收到请求的一端**。本机在 Q1 或 Q2，收到 `PRIVATE CALL SETUP REQUEST`。请求的 Call identifier IE 与本机保存的该通呼叫标识相同，Call type IE 为 `EMERGENCY PRIVATE CALL`，请求 SDP 正文声明的媒体会话可以建立。依据：Release 19 Stage 3，[TS 24.379 V19.4.0 §11.2.3.4.5.6 第 1 项，印刷页 533](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=534)。

### 回什么：先保存，再从本机保存值组包

按第 1(a–d) 项，客户端须按 §11.2.1.1.2，以本次收到的 SDP offer IE 生成**并保存**紧急呼叫的 SDP 应答。将本机保存的主叫 ID 更新为请求的主叫 MCPTT 用户 ID，将被叫 ID 更新为**本机自己的** MCPTT 用户 ID。按 §15.1.7 生成 `PRIVATE CALL ACCEPT`，其中四项按下表填写。

| ACCEPT 字段 | 取值 |
| --- | --- |
| Call identifier IE | 本机已保存的呼叫标识，与请求值匹配。 |
| MCPTT user ID of the caller IE | 更新后保存的主叫 ID，来源是请求的主叫字段。 |
| MCPTT user ID of the callee IE | 更新后保存的被叫 ID，来源是本机自己的 MCPTT 用户 ID，不是从请求的被叫字段抄回。 |
| SDP answer IE | 刚刚生成并保存的紧急 SDP 应答，不是原样送回对端的 offer。 |

[ACCEPT 消息字段见表 15.1.7.1-1，印刷页 607](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=608)。这里的条件是**会话可以建立**。生成 SDP 应答、发出 ACCEPT，均不能据此断定媒体已经建立或对端已经收件。

### 什么时候换状态

| 收到请求时本机的状态 | 发送 ACCEPT 前：第 1(e–g) 项 | 第 1(h) 项 | 发送后：第 1(i–j) 项 |
| --- | --- | --- | --- |
| Q1，普通私呼进行中 | 将 ProSe 每包优先级设为 TS 24.483 所述离网 MCPTT 紧急私呼对应值；紧急取消重传计时器 TFP6 **若在运行则停止**；启动隐式降级计时器 TFP8。 | 按 [§11.2.1.1.1 的发送规则](offnetwork-private-monp-and-sdp.md)回送 ACCEPT。 | 把保存的当前呼叫类型设为 `EMERGENCY PRIVATE CALL`，进入 Q2。 |
| Q2，紧急私呼进行中 | 第 1(e–g) 项以 Q1 为条件，不在此分支重设优先级、停 TFP6 或启动 TFP8。 | 按同一规则回送 ACCEPT。 | 保持 Q2；第 1(i) 项不要求重写当前呼叫类型。 |

处于 Q2 并不能省掉生成应答、更新主被叫 ID、组包和回包。若收到的是紧急请求但媒体不能建立，查[接收端回 REJECT 的分支](offnetwork-private-emergency-upgrade-failure.md)（本条第 2 项）。

若本机**收到的是回应本机请求、呼叫标识相同的 ACCEPT**，则按接收 ACCEPT 时的状态选入口：[Q2 收到 ACCEPT 后的回 ACK、计时器和媒体条件](offnetwork-private-q2-matching-accept.md)（§11.2.3.4.5.3），或 [Q1 收到 ACCEPT 后回 ACK 并保持 Q1](offnetwork-private-type-release-and-accept-ack.md)（§11.2.3.4.7A）。
