# 离网 MCPTT 私呼：新建呼叫的媒体无法建立，被叫怎样拒绝？

**被叫在 P0 或 P1，收到的建呼标识与本机所存标识不同，且请求的媒体建不起来时，须回 `PRIVATE CALL REJECT` 并启动 TFP7。** 拒绝原因不一定写 `MEDIA FAILURE`：如果有要求限制呼叫失败通知，且被叫用户配置档的 `FailRestrict` 为 `true`，写 `FAILED`。

这是 [TS 24.379 V19.4.0 §11.2.2.4.3.1（Rel-19，Stage 3），印刷页 518–519](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=519) 的离网私呼自动开始章节。收到的是 `PRIVATE CALL SETUP REQUEST`；“媒体建不起来”指该请求 SDP 正文声明的媒体会话无法建立。该条入口没有另列 `Commencement mode IE` 的取值，不从相邻的成功分支借入这一条件，也不据此推断所有开始模式共用本条。

| 回复中怎么填 | 被叫用什么值 |
| --- | --- |
| Call identifier IE | 先保存这次请求的呼叫标识，再用新保存的值。不能用本机之前保存的另一个标识。 |
| 主叫 MCPTT 用户 ID | 保存请求中的主叫 ID，再将这个值填入回复。 |
| 被叫 MCPTT 用户 ID | 保存被叫**自己的** MCPTT 用户 ID，再将它填入回复。 |
| Reason IE | 同时满足“有要求限制呼叫失败通知”和用户配置档 `/<x>/<x>/Common/PrivateCall/FailRestrict` 为 `true` 时，填 `FAILED`；其余情况填 `MEDIA FAILURE`。只开启配置、没有要求限制通知，仍填 `MEDIA FAILURE`。 |

被叫按 §15.1.8 生成 REJECT，按[离网私呼收发规则](offnetwork-private-monp-and-sdp.md)回送给发起端。无论入口是 P0 还是 P1，都要启动 TFP7，等待带同一呼叫标识的消息。第 7 项只要求**原在 P0 时进入 P1**；原在 P1 没有再转到另一个状态的步骤。本条没说立即清除所存标识，也没说 P1 已有计时器时如何实现“启动”。第 2 项将收到的消息印作 `PRIVATE CALL SETUP`，入口写的是 `PRIVATE CALL SETUP REQUEST`，不是要求再收第二条消息。

**同一个 FAILED 不足以定位原因。** 媒体可建、但 MIKEY-SAKKE 签名验证失败，查[自动建呼的验签分支](offnetwork-private-auto-control.md)，不套本条的计时和状态动作。双方已在通话中，收到**相同**呼叫标识的紧急升级请求，查[呼叫类型控制 Q1/Q2 的媒体失败](offnetwork-private-emergency-upgrade-failure.md)：新建呼叫与升级请求的标识比较、被叫 ID 取值依据以及后续状态不同。
