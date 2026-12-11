# 一个参与者取消会议状态订阅，控制功能何时要结束临时组内所有 NCF 的订阅？

先分清是谁的订阅。参与者在控制 MCPTT 功能（CF）订阅会议状态；CF 也会[向非控制 MCPTT 功能（NCF）订阅会议状态](conference-control-subscribe-to-partner-groups.md)。结束前者的一份订阅，不一定要结束后者。

| CF 遇到的事件 | CF 须怎样处理 |
|---|---|
| 收到按 RFC 6665 终止会议事件包订阅的 SIP SUBSCRIBE | 按 RFC 6665 向请求方发送 SIP **200 (OK)**。若临时组会话中**这通正在进行的 MCPTT 呼叫**已没有该事件包的剩余订阅，CF 还须按 RFC 6665 终止该临时组会话内**所有 NCF** 的会议事件包订阅。 |
| 订阅定时器到期 | 如果同一范围内已没有剩余订阅，CF 须按 RFC 6665 终止该临时组会话内所有 NCF 的会议事件包订阅。定时器分支没有要求发送上述 200。 |

所以，收到终止请求时是否回 200，不取决于这是不是最后一份订阅；是否触发整组的订阅清理，才要检查剩余订阅。清理的是会议事件包订阅，不是释放 MCPTT 呼叫。另见[控制功能接收入站订阅](conference-control-subscription-admission.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.4.4，终止请求步骤 1–2 及订阅定时器到期段。
