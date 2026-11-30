# 离网 MCPTT 广播组呼：发起端 TFB2 到期怎样重传公告？

**发起 UE 处于 `B2`，本地 `TFB2` 到期：MCPTT 客户端用已存值生成并发出 `GROUP CALL BROADCAST`，随后重启 `TFB2`，保持 `B2`。**

依据是 **Rel‑19 Stage 3，TS 24.379 V19.4.0 [§10.3.2.4.9，印刷页 412](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=413)**。`B2` 是广播组呼进行中；`TFB2` 是发起端的广播重传计时器。这条处理的是发起 UE 的本地计时器事件。

先按 §15.1.20 生成公告，并把下列五项填入对应信息元素（IE）。呼叫标识沿用本次呼叫的已存值，不为重传另分配一个。

| 公告中的 IE | 取值 |
| --- | --- |
| `Call identifier` | 本次呼叫已存的呼叫标识 |
| `Call type` | 已存的当前呼叫类型 |
| `Originating MCPTT user ID` | 本次呼叫已存的发起 MCPTT 用户 ID |
| `MCPTT group ID` | 本次呼叫已存的 MCPTT 组 ID |
| `SDP` | 本次呼叫已存的 SDP 正文 |

按 §10.2.1.1.1 发送公告，然后重启 `TFB2`。这一分支没有重启 `TFB1`、重新建立媒体、重新启动话权控制或发送结束消息的步骤，也没有等待其他 UE 确认的步骤。上表只列本条要求赋值的字段，不替代完整消息格式，也不能据此认定两次发出的公告逐字节相同。

排查时先分清是哪一端的事件。发起端重传不证明另一端收到了公告。若另一端在 `B2` 或 `B4` **实际收到同一呼叫标识的公告**，转查[匹配公告的收件规则](offnetwork-broadcast-matching-messages.md)，那是该端重启 `TFB1` 的入口。若本端 `TFB1` 到期或用户要求释放，转查[释放规则](offnetwork-broadcast-user-release-and-duration-expiry.md)。`TFB2` 怎样首次启动见[发起与首次接收](offnetwork-broadcast-start.md)。若规范未规定当前状态如何处理该计时器的到期，另查[兜底规则](offnetwork-broadcast-unhandled-events.md)。重传等待多长，看 [`TFB2` 的默认值、上限和配置路径](offnetwork-broadcast-timer-values.md)。
