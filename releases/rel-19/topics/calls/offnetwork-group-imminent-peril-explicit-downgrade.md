# 离网 MCPTT 组呼：显式结束迫近危险模式后，本端怎样回到普通组呼？

收到或发出 `GROUP CALL IMMINENT PERIL END` 不是挂断组呼。转到 T2 后，普通组呼仍在进行。

## 发起：T3 中谁可以提出降级

本端处于 T3（迫近危险组呼进行中），收到显式降级指示。指示来自将这通呼叫升级的 MCPTT 用户，或来自有授权且用户配置中 ImminentPerilCall/Cancel 叶节点存在并为 true 的用户。客户端保存普通组呼类型和对应的离网 ProSe 每包优先级，把当前 UTC 和本端 MCPTT 用户 ID 记录为最后类型变更时间和用户。客户端发出迫近危险模式结束通知，停止 TFG14，初始化并启动重发控制，进入 T2。本条不要求升级者是原组呼发起人。

## 重发：T2 中先发，再按递增后的计数判断

本端处于 T2，迫近危险模式结束通知的重发计时器到期。客户端使用已存呼叫和类型变更记录重发通知，随后递增重发计数。递增后的计数仍小于上限，才重启计时器。上限判断不决定本轮是否发送。本端保持 T2。

## 接收：接收端从自己的 T3 转入 T2

本端处于 T3，收到本分支处理的 GROUP CALL IMMINENT PERIL END。客户端保存通知所载最后类型变更时间和用户，把本地类型和相应离网每包优先级改为普通组呼，停止 TFG14，进入 T2。本分支未列回 ACK 或启动重发控制。

这是本端呼叫类型控制，不证明整通组呼结束、告警撤销或其他 UE 已降级。本文不规定编码、接收校验或重发间隔与上限的具体值，不覆盖紧急模式、在网或 MCVideo。

消息字段另见 [MONP 字段表](offnetwork-group-monp-message-contents.md)。[紧急模式的显式降级](offnetwork-group-emergency-explicit-downgrade.md) 走另一组状态和许可。[印刷页 406](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=407) 的 §10.2.3.4.8.7 为 Void，§.8 和 §.9 是另列的隐式降级入口。

依据：TS 24.379 V19.4.0 [§10.2.3.4.8.4 起始，印刷页 404](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=405)、[§.8.4 续页及 §.8.5–.6，印刷页 405](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=406)。[结构化记录](offnetwork-group-imminent-peril-explicit-downgrade.json)

对应计时器到期、而非显式通知的本端分支，见[隐式优先级结束](offnetwork-group-implicit-downgrade.md)。
