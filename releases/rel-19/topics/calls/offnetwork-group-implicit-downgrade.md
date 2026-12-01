# 离网 MCPTT 组呼：哪个计时器到期会隐式结束特殊模式？

紧急组呼是 **T1 + TFG13 到期**，迫近危险组呼是 **T3 + TFG14 到期**。两条都是本端返回 T2，普通组呼仍在进行。

两条要求相同的本端动作：客户端记录当前 UTC 和这通呼叫的原发起 MCPTT 用户 ID，分别作为最后类型变更的时间和用户。客户端将保存的呼叫类型改为普通组呼（BASIC GROUP CALL），将保存的 ProSe 每包优先级改为普通离网 MCPTT 组呼对应类别，进入 T2（普通组呼仍在进行）。 最后变更用户记原发起者的 ID，不是自动取本机用户 ID；两者可能是同一人。

两条都未列发送 END、等待 ACK 或释放整通组呼。只判断本端类型控制，不证明其他 UE 已降级、组告警已撤销或媒体状态。不推断计时器数值、编码或其他状态。

§10.2.3.4.8.7 为 Void，不是第三条入口。发 END 的另外两个过程见[显式紧急降级](offnetwork-group-emergency-explicit-downgrade.md)和[显式迫近危险降级](offnetwork-group-imminent-peril-explicit-downgrade.md)。

[类型控制释放](offnetwork-group-type-release-and-unhandled-events.md)另查四项记录的清理和 T0；隐式优先级结束进入 T2。

依据：TS 24.379 V19.4.0 [§10.2.3.4.8.8–.9，印刷页 406](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=407)；同页 .7 仅作范围边界。[结构化记录](offnetwork-group-implicit-downgrade.json)

到期前的 [TFG13/TFG14 时长计算](offnetwork-group-implicit-downgrade-timer-calculation.md)另查；用最后类型变更时间，不用呼叫开始时间。
