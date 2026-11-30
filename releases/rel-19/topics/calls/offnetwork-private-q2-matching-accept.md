# 离网 MCPTT 紧急私呼：Q2 收到匹配的 ACCEPT 后怎样处理？

**每次收到匹配的 ACCEPT 都保存应答并回 ACK，留在 Q2。** 是否停 TFP1、启动 TFP8 或建立媒体，要分别看各自的条件。依据 [TS 24.379 V19.4.0 §11.2.3.4.5.3，印刷页 532](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=533)。这是 Release 19 Stage 3，适用离网 MCPTT 客户端的呼叫类型控制。

**入口：** 本机已在 Q2（紧急私呼进行中），收到 `PRIVATE CALL ACCEPT`，它回应的是 `PRIVATE CALL SETUP REQUEST`，且呼叫标识相同。

1. 从 ACCEPT 取 **SDP answer IE**，保存为 **emergency answer SDP**。
2. 按 §15.1.11 生成 `PRIVATE CALL ACCEPT ACK`：呼叫标识、主叫 MCPTT 用户 ID、被叫 MCPTT 用户 ID 都填本机保存的值。按 [§11.2.1.1.1 的 MONP 发送规则](offnetwork-private-monp-and-sdp.md)回送。
3. TFP1（建呼请求重传）**在运行才停止**；TFP8（隐式降级）**未运行才启动**。已在运行的 TFP8 不因本条重启。
4. 如果媒体会话**还没有按本次收到的应答 SDP 正文建立**，就按已保存的 emergency answer SDP 正文建立。已经按该正文建立，才跳过本次建媒体步骤。
5. 保持 Q2。

例如，对端重复发来匹配 ACCEPT，TFP1 已停、TFP8 在跑，且媒体已按收到的 SDP 正文建立：本机仍要保存应答并再回 ACK，不重启 TFP8，也不再次建媒体。重复收到消息本身并不判定媒体是否已按该正文建立；本条没定义如何比较正文。

**几条容易看错的入口：**

- 本机在 Q1 收到用户升级指示且配置允许，或在 Q2 遇到 TFP1 到期且 CFP1 小于上限，查[首发和重传](offnetwork-private-outgoing-emergency-upgrade.md)。本条的事件是收到匹配的 ACCEPT。

- 同样是匹配的 ACCEPT，本机在 Q1 时，[§11.2.3.4.7A 的 Q1 分支](offnetwork-private-type-release-and-accept-ack.md)规定回 ACK 并留在 Q1，不从 Q2 搬入保存紧急应答、计时器或媒体动作。
- `I_MESSAGE` 验签是[基本控制接收初始自动建呼请求](offnetwork-private-auto-control.md)时、满足 SDP **offer** 条件的步骤，见 [§11.2.2.4.3.2 第 5 项，页 519](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=520)。它不是本条处理 ACCEPT **answer** 的媒体判据。匹配 ACCEPT 或回 ACK 也不证明端到端安全验证成功。
- 本条收到的是 ACCEPT。若收到的是对端发来的紧急 SETUP REQUEST，查[接收请求并回 ACCEPT](offnetwork-private-incoming-emergency-upgrade.md)。收到 ACCEPT ACK、RTP、释放消息或 TFP8 到期也不属于本条。Q 和 P 并行，见 [§11.2.3.1，页 528](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=529)；本机保持 Q2 或发出了 ACK，都不能证明对端状态、媒体已送达或话权已获。TFP8 到期另查[隐式降级](offnetwork-private-implicit-downgrade.md)。Q2 收到匹配 REJECT 或 TFP1 到期且 CFP1 等于上限，另查[升级失败分支](offnetwork-private-emergency-upgrade-failure.md)。
