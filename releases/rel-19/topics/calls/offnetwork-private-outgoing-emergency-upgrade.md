# 离网 MCPTT 私呼：本机怎样发起紧急升级，何时重发？

**本机在普通私呼 Q1，用户要求升级且配置允许，客户端沿用该通呼叫的标识，发出紧急 SETUP REQUEST，再进入 Q2。** 已在 Q2 的重传由另一个事件触发：TFP1 到期，且重传前 CFP1 **小于**上限。依据 Release 19 Stage 3，[TS 24.379 V19.4.0 §11.2.3.4.5.1–.2，印刷页 531–532](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=532)。

## 第一次请求：在 Q1 检查用户指示和授权

本机状态是 Q1（普通私呼进行中），收到 MCPTT 用户要求把该通呼叫升级为紧急私呼的指示，且用户配置（TS 24.483）的 `/<x>/<x>/Common/PrivateCall/EmergencyCall/Authorised` 为 `true`。两个条件都满足，才走 §11.2.3.4.5.1：

1. 按 §11.2.1.1.2 生成并保存紧急 SDP offer。把保存的主叫 ID 更新为**本机用户**的 MCPTT 用户 ID，被叫 ID 更新为**另一方用户**的 MCPTT 用户 ID。保存当前用户位置，把保存的当前呼叫类型设为 `EMERGENCY PRIVATE CALL`。
2. 按 §15.1.5 生成 `PRIVATE CALL SETUP REQUEST`，填写下表。User location IE 可填可不填；第 1 步保存当前位置是必做动作。
3. 将 ProSe 每包优先级设为 TS 24.483 所述离网紧急 MCPTT 私呼对应值，随后按[§11.2.1.1.1 的发送规则](offnetwork-private-monp-and-sdp.md)发给另一端客户端。
4. 将 CFP1 初始化为 **1**，启动 TFP1；紧急状态取消的重传计时器 TFP6 **若在运行则停止**。进入 Q2（紧急私呼进行中）。

主叫、被叫 ID 按本次请求的本机和另一方填写。即使本机在旧通话中是被叫，这次请求仍把本机的用户 ID 写进主叫字段。呼叫标识使用本机已保存的值；本分支没有分配新标识。§11.2.3.4.5.1 也未要求立即启动隐式降级计时器 TFP8。

## 重传：先检查上限，再加一

本机处于 Q2，私呼请求重传计时器 TFP1 **已到期**，且当前 CFP1 **小于**它的上限。此时按 §11.2.3.4.5.2：

1. **可以**用当前用户位置更新保存的位置。
2. 将 CFP1 加 1；按 §15.1.5 重新生成 `PRIVATE CALL SETUP REQUEST`，依下表读取保存值。
3. 按 §11.2.1.1.1 发给另一端客户端，启动 TFP1，留在 Q2。

检查的是**加一前**的计数。若到期时 CFP1 已**等于**上限，改查[到限分支](offnetwork-private-emergency-upgrade-failure.md)（§11.2.3.4.5.5）。若加一才到上限，本次仍须重发；不能只拿加一后的数省略本次发送。

## 两次生成消息分别用哪些字段

| `PRIVATE CALL SETUP REQUEST` 的 IE | 首发：§11.2.3.4.5.1 第 6 项 | 重传：§11.2.3.4.5.2 第 3 项 |
| --- | --- | --- |
| Call identifier | 本机保存的本通呼叫标识。 | 本机保存的呼叫标识。 |
| MCPTT user ID of the caller / callee | 刚更新并保存的本机／对端用户 ID。 | 所保存的主叫／被叫 ID。 |
| Commencement mode | `AUTOMATIC COMMENCEMENT MODE`。 | `AUTOMATIC COMMENCEMENT MODE`。 |
| Call type | 保存的当前类型，首发刚设为 `EMERGENCY PRIVATE CALL`。 | 保存的当前类型。 |
| SDP offer | 刚生成并保存的紧急 SDP offer。 | 读取保存的紧急 SDP offer，不从本条推得须重新协商。 |
| User location | 可带；若带，填保存的当前位置。 | 可带；若带，填保存的位置。第 1 项可更新位置，不要求更新才能带，也不要求更新了就带。 |

字段定义见[表 15.1.5.1-1，印刷页 606](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=607)。重传重新组包，位置可选，不能把它理解为必须逐字节复制第一次请求。收到了与本通呼叫匹配的应答时，Q2 分别查[收到 ACCEPT 后的 ACK、计时器及媒体](offnetwork-private-q2-matching-accept.md)或[收到 REJECT 的处理](offnetwork-private-emergency-upgrade-failure.md)；收到的是另一端发来的同一呼叫紧急请求，则查[接收端的媒体可建分支](offnetwork-private-incoming-emergency-upgrade.md)或[接收端的媒体不可建分支](offnetwork-private-emergency-upgrade-failure.md)。本页的 P/Q 区分以[§11.2.3.1，印刷页 528](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=529)为依据：普通建呼还在 P2，另查[P2 的重传和失败分支](offnetwork-private-auto-setup-exits.md)。本机发出请求、进入 Q2 都不足以判断对端已升级或媒体已建立。
