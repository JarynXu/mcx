# 离网 MCPTT 紧急私呼升级失败：收到拒绝和重传到限有什么不同？

**本机在 Q2 收到匹配的 REJECT，把保存的呼叫类型改为普通私呼，进入 Q1；TFP1 到期且 CFP1 等于上限，才走本节的 Q0 分支。** 这两条是本机的呼叫类型控制。收到同一呼叫的紧急升级请求的一端，若本机在 Q1 或 Q2 且无法建立所请求的媒体，发 REJECT 后留在原状态。范围：离网 MCPTT，Release 19 Stage 3，TS 24.379 V19.4.0 [§11.2.3.4.5.4–.6，印刷页 532–533](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=533)。

## 发出建呼请求的一端：先分收到拒绝还是计时到期

| 本机在 Q2（紧急私呼进行中）时的事件 | 本机 MCPTT 客户端必须怎么做 |
| --- | --- |
| 收到对 `PRIVATE CALL SETUP REQUEST` 的 `PRIVATE CALL REJECT`，且收到的 Call identifier IE 与本机保存的标识相同。 | TFP1 正在运行才停止它。将 ProSe 每包优先级设为 TS 24.483 所述离网普通 MCPTT 私呼的值；把保存的当前呼叫类型设为 `PRIVATE CALL`，进入 Q1（普通私呼进行中）。见 §11.2.3.4.5.4。 |
| 建呼请求重传计时器 TFP1 到期，且重传计数器 CFP1 **等于**上限。 | 清除保存的当前呼叫类型和 ProSe 每包优先级，进入 Q0（等待呼叫建立）。见 §11.2.3.4.5.5。 |

收到匹配 REJECT 时，TFP1 没运行只影响停表，仍执行改优先级和类型、进入 Q1。§11.2.3.4.5.4 不按 Reason 选择 Q 状态，也未规定重建普通私呼媒体或停止 TFP8。呼叫标识不同只说明本条不适用。确认当前 Q 没有其他处理规定后，才按[未规定事件的规则](offnetwork-private-type-unhandled-events.md)处理。计时分支需要 **TFP1 到期**；计数等于上限不等于已到期。若 TFP1 到期且 CFP1 仍小于上限，查[紧急建呼的重传](offnetwork-private-outgoing-emergency-upgrade.md)，不走到限出口。

§11.2.3.4.5.5 印作 `equal to the upper`。同组重传入口 §11.2.3.4.5.2 用 CFP1 的上限做“小于”判断，[表 C.2.2-1，页 719](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=720)也标明 CFP1 的上限与对应的 TFP1。这里按“等于上限”读，不扩大为“大于或等于”。这也不是普通发起端 P2 的[模式分支](offnetwork-private-auto-setup-exits.md)。

## 收到升级请求的一端：媒体建不了才走此拒绝

本机在 Q1 或 Q2，收到 `PRIVATE CALL SETUP REQUEST`，Call identifier IE 与本机保存的本次呼叫标识相同，Call type IE 为 `EMERGENCY PRIVATE CALL`。该请求 SDP 正文声明的媒体会话无法建立时，按 [§11.2.3.4.5.6 第 2 项，页 533](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=534)：

1. 生成 `PRIVATE CALL REJECT`。呼叫标识、主叫 MCPTT 用户 ID 和被叫 MCPTT 用户 ID 都取收到的 SETUP REQUEST 对应字段。消息格式见 [表 15.1.8.1-1，页 607](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=608)。
2. 若**有要求限制呼叫失败通知，且**用户配置（TS 24.483）的 `/<x>/<x>/Common/PrivateCall/FailRestrict` 为 `true`，Reason IE 填 `FAILED`；其他情况填 `MEDIA FAILURE`。该条未在这里指定限制通知要求的字段。
3. 按[MONP 发送规则](offnetwork-private-monp-and-sdp.md)回送 REJECT，**保持原来的 Q1 或 Q2**。

若是不同呼叫标识的新建请求，且本机基本控制在 P0 或 P1，查[建呼阶段的媒体失败拒绝](offnetwork-private-setup-media-failure.md)，不要套用这里的 Q 状态和字段来源。媒体可建时按[第 1 项回 ACCEPT](offnetwork-private-incoming-emergency-upgrade.md)，不走本页的拒绝分支。发出 REJECT 不证明对端已收到或已经进入 Q1；不把接收侧的 FailRestrict 或媒体判据加到发起侧的 REJECT 处理上。

匹配的 `PRIVATE CALL ACCEPT` 走 [Q2 接受分支](offnetwork-private-q2-matching-accept.md)，TFP8 到期另查[隐式降级](offnetwork-private-implicit-downgrade.md)。[§11.2.3.1，页 528](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=529)规定 Q 与基本控制 P 并行。若本机基本控制在 P4，同一 TFP1 到期、CFP1 到限事件另查 [§11.2.2.4.5.8，页 527](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=528)，P 的四项动作见[基本控制 P4 的紧急请求到限出口](offnetwork-private-p4-emergency-no-response.md)，不能从 Q0 补推 P 的转换、跨机执行顺序或媒体已清理。
