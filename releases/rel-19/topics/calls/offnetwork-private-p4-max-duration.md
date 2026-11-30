# 离网 MCPTT 私呼：最大通话时长到期，P4 怎样终止媒体？

**本机的基本呼叫控制在 P4（参与进行中的通话），TFP5 到期，本机就必须终止媒体会话。** 这是离网 MCPTT 私呼的最大通话时长出口，不以用户挂断、收到释放消息或收到确认为前提。依据：[TS 24.379 V19.4.0，Release 19 Stage 3，§11.2.2.4.5.6，印刷页 527](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=528)。

该条规定本机 MCPTT 客户端做四件事，依次列为：

1. 终止媒体会话。
2. 启动 **TFP7**，等待带同一呼叫标识的消息。
3. 释放**呼叫类型控制状态机**。
4. 基本呼叫控制进入 **P1（忽略同一呼叫标识）**。

本条没有发送 RELEASE 或等待 ACK 的步骤。本机终止媒体不证明对端也已终止。进入 P1 不是立即清掉本机保存的呼叫标识；该标识的清除与进入 P0 另见 [P1 中 TFP7 到期的 §11.2.2.4.5.7](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=528)。基本控制 P 与类型控制 Q 并行（[§11.2.3.1，页 528](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=529)）；释放类型控制状态机不等于给它指定一个 Q 状态。

**诊断时看触发事件，不只看结果 P1。** 若记录是「停止 TFP5」，先找是什么事件让它停表。[紧急建呼或取消紧急状态重传到限](offnetwork-private-p4-emergency-no-response.md)也会从 P4 进入 P1，但对应条文是**停止** TFP5，没有列出终止媒体。若记录是本机用户请求挂断、收到 RELEASE 或匹配的 RELEASE ACK，查[正常释放的信令和清理分支](offnetwork-private-release.md)。若实际到期的是 Q2 的 TFP8，查[紧急私呼的隐式降级](offnetwork-private-implicit-downgrade.md)，不用 P4 的 TFP5 规则。

**要查 TFP5 多久到期？** [计时器表的 TFP5 行](offnetwork-private-timer-values.md)给出业务配置的 `/<x>/OffNetwork/PrivateCall/MaxDuration` 及出处（[表 B.3.2-1，页 714](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=715)）。该行没有给数值默认值，不可用它推定设备上的通话时长。
