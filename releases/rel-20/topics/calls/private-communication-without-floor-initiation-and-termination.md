# 在网无话权私用通信：发起、收件通知、拒接与结束

收到私用通信请求，不等于接听或建成通信。拒接和结束自己参与的通信，也是两项不同的机制。这五条只管在网无话权私用通信。

| 动作 | 要求 | MCX 业务须提供什么 |
| --- | --- | --- |
| UE 发起 | `R-6.7.5-001` | MCX 业务须提供手段，使 MCX UE 能向该 UE 当前 MCX 用户获准联系的任一 MCX 用户发起无话权私用通信。原文未限定为手动发起。 |
| 用户发起自动开始 | `R-6.7.5-002` | MCX 业务须提供手段，使 MCX 用户能向自己获准联系的任一 MCX 用户发起这类自动开始的通信。自动开始不等于业务自行发起。 |
| 请求收件通知 | `R-6.7.5-003` | MCX 业务须提供手段，使发送侧获授权的 MCX 用户获知接收侧 MCX 用户已收到无话权私用通信请求。收到请求不等于接听、通信已建立，或某台 UE 已发出自动建呼确认。原文不限定手动或自动开始。 |
| 拒接 | `R-6.7.6-001` | MCX 业务须给 MCX 用户提供拒接无话权私用通信的机制。此编号没有写参与者条件，也未规定拒接的具体阶段或信令截止点。拒接不是把请求忽略。 |
| 参与者结束 | `R-6.7.6-002` | MCX 业务须提供手段，让该 MCX 用户结束自己参与的无话权私用通信。本条不规定各端状态、媒体或信令何时变化。 |

结束一行的 `Participant` 条件不转套到拒接。五项都是业务能力要求，不是 SIP 流程、授权成功、通知送达或通信结果的保证。

A.1（MCPTT，页 74）、B.1（MCVideo，页 85）、C.1（MCData，页 96）的对应子行均列五项；不将 §6.7 总题行 NA 套入子行。

- [私用通信发起授权与时长](private-communication-administrative-permissions-and-duration.md)核管理侧可授予哪些权限；本页核已具备相应授权时的发起手段。
- [MCPTT 建立证据](private-call-commencement-evidence.md)、[用户终止与忽略](private-call-user-termination.md)、[回叫请求](private-call-callback-request.md)的主结论出自 TS 22.179。两份规范有同号条文和附录映射，不能按编号把动作合并。

依据：[3GPP TS 22.280 V20.2.0（Rel-20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip)，第 6 章标题（印刷页 31），§6.7.5（页 40）、§6.7.6（页 41）及表 A.1/B.1/C.1。[结构化记录](private-communication-without-floor-initiation-and-termination.json) · [来源目录](../../sources.json)
