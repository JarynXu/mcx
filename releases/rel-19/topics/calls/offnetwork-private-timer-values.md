# 离网 MCPTT 私呼：TFP1 至 TFP9 取什么值，从哪一份配置读？

离网私呼中，“等重传”和“等用户”是两种等待：建立请求重传（TFP1）默认 **40 毫秒**；等被叫用户应答（TFP2）默认 **30 秒**，上限 **60 秒**。九个计时器均可配置，其中 TFP5、TFP8 从**业务配置**读，其余七个从 **UE 初始配置**读。

| 计时器及用途 | 默认值 | 最大值 | 配置来源及叶节点 |
| --- | --- | --- | --- |
| `TFP1`（重传建呼请求） | 40 毫秒 | 未列 | UE 初始配置：`/<x>/OffNetwork/Timers/TFP1` |
| `TFP2`（等被叫用户应答） | 30 秒 | 60 秒 | UE 初始配置：`/<x>/OffNetwork/Timers/TFP2` |
| `TFP3`（重传释放请求） | 40 毫秒 | 未列 | UE 初始配置：`/<x>/OffNetwork/Timers/TFP3` |
| `TFP4`（重传接受消息） | 40 毫秒 | 未列 | UE 初始配置：`/<x>/OffNetwork/Timers/TFP4` |
| `TFP5`（限制通话时长） | 未列 | 未列 | 业务配置：`/<x>/OffNetwork/PrivateCall/MaxDuration` |
| `TFP6`（重传取消紧急状态消息） | 40 毫秒 | 未列 | UE 初始配置：`/<x>/OffNetwork/Timers/TFP6` |
| `TFP7`（等待具有同一呼叫标识的消息） | 1 秒 | 未列 | UE 初始配置：`/<x>/OffNetwork/Timers/TFP7` |
| `TFP8`（隐式降级） | 180 秒 | 未列 | 业务配置：`/<x>/OffNetwork/PrivateCall/CancelTimeout` |
| `TFP9`（等对端的建呼响应） | 30 秒 | 60 秒 | UE 初始配置：`/<x>/OffNetwork/Timers/TFP9` |

TFP1、TFP3、TFP4、TFP6 的取值还取决于 D2D 特性（sidelink 周期）。表中“未列”既不等于零，也不等于没有限制。 查 TFP5 在本机 P4 到期后的完整动作，见[最大通话时长出口](offnetwork-private-p4-max-duration.md)。TFP5 虽名为“最大时长”，表里给的是设置这个时长的配置项，没有给出时长数值；TFP8 的 180 秒是默认值，不是上限。表中数字不证明某台设备当前用了什么值。

依据：Rel‑19 Stage 3，[TS 24.379 V19.4.0 规范性附录 B §B.3.2 表 B.3.2-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=714)，标题在印刷页 713，[TFP1–TFP5 在页 714](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=715)，[TFP6–TFP9 在页 715](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=716)。配置路径按该表所引 TS 24.483；本表未规定节点缺失或无效时如何取值。

## 看计时器何时动作，先分表格和流程

[§B.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=709) 说明附录列的是简表。下列三栏只概述原因和动作；要判断某次呼叫，仍须看客户端的状态、事件、模式及计数器。**重传计数上限是次数，不是计时器的时长上限。**

| 计时器 | 启动原因 | 正常停止 | 到期动作（表中概要） |
| --- | --- | --- | --- |
| `TFP1` | 发出私呼建立请求 | 收到接受或拒绝消息 | 重发建立请求、相关计数器加一；达计数上限时视被叫不可用，结束建呼。 |
| `TFP2` | 收到私呼建立请求 | 用户回应来电通知 | 启动 TFP7，并发送拒绝消息。 |
| `TFP3` | 发出释放消息 | 收到释放确认 | 重发释放消息、相关计数器加一；达计数上限时视接收端不再可用，释放呼叫。 |
| `TFP4` | 发出接受消息 | 收到接受确认或 RTP 媒体 | 重发接受消息、相关计数器加一；达计数上限时视接收端不再可用，通知建呼失败。 |
| `TFP5` | 呼叫建立 | 呼叫终止 | 终止通话。 |
| `TFP6` | 发出取消紧急状态消息 | 收到取消紧急状态确认 | 重发取消消息、相关计数器加一；达计数上限时视接收端不再可用，通知建呼失败。 |
| `TFP7` | 呼叫被拒绝、终止或失败 | 表中为短横线（-） | 复位呼叫控制状态机。 |
| `TFP8` | 原表空白 | 原表空白 | 原表空白 |
| `TFP9` | TFP1 到期、CFP1 等于上限且为手动开始模式 | 收到接受或拒绝消息 | 启动 TFP7。 |

例如，[发起端在 P2 等建呼响应](offnetwork-private-auto-setup-exits.md)时，TFP1 到期且 CFP1 **等于**上限，不能据 TFP1 简表一律判定建呼结束。[§11.2.2.4.2.4–.5](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=518) 区分模式：自动模式启动 TFP7、释放呼叫类型控制状态机并进入 P1；[手动模式](offnetwork-private-manual-answer.md)启动 TFP9，仍留在 P2。终接端则要区分[已发接受消息后在 P5 等确认](offnetwork-private-auto-accept-wait.md)和等用户决定是否应答。在紧急 Q2，TFP1 到期时按 CFP1 分流：小于上限，查[紧急请求重传](offnetwork-private-outgoing-emergency-upgrade.md)；等于上限，查[到限分支](offnetwork-private-emergency-upgrade-failure.md)。收到匹配 REJECT 是另一入口，也见该页。

TFP7 的停止栏印作短横线；TFP8 的启动、正常停止和到期三栏都是空白。后者不能解读为“到期什么也不做”：当呼叫类型控制已处在紧急私呼进行态 Q2，[§11.2.3.4.6A（页 535）](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=536) 规定 TFP8 到期时转为普通私呼并进入 Q1。媒体会话如何建立、每包优先级和本地类型怎样改变，见[紧急私呼的隐式降级](offnetwork-private-implicit-downgrade.md)。Q2 收到匹配 ACCEPT 的启动条件另见[建呼接受分支](offnetwork-private-q2-matching-accept.md)；此时 TFP8 已运行就不重启。另需注意 TFP6 的消息名称：表中写 `PRIVATE EMERGENCY CALL CANCEL`，而[§11.2.3.4.6.2–.3（页 534–535）](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=535) 写 `PRIVATE CALL EMERGENCY CANCEL`；检查具体重传、到限或确认时读[显式取消的 Q 分支](offnetwork-private-explicit-downgrade.md)，不把表里的消息词序解释为另一种消息。
