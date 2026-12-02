# 收到紧急私呼释放请求：哪些状态要复位

TS 24.379 V19.4.0 §6.2.8.1.18；限紧急私呼正在建立或进行中，且 MCPTT 会话收到释放请求。

## 紧急私呼状态回到 MEPC 1

适用条件：收到释放请求时，紧急私呼状态为 MEPC 2。

须将 MEPC 设为 MEPC 1: emergency-pc-capable。

依据：§6.2.8.1.18 步骤 1(a)（印刷页 84）。

## 只有待确认的本次优先级才清回普通

适用条件：收到释放请求时，紧急私呼状态为 MEPC 2，且该私呼的优先级状态为 MEPP 4: confirm-pending。

须将该私呼的 MEPP 设为 MEPP 1: no-emergency。

依据：§6.2.8.1.18 步骤 1(b)（印刷页 84）。

## 只有待确认的私呼紧急告警才清除

适用条件：收到释放请求时，紧急私呼状态为 MEPC 2，且私呼紧急告警状态为 MPEA 2: emergency-alert-confirm-pending。

须将 MPEA 设为 MPEA 1: no-alert。此项不要求本次 MEPP 也处于待确认。

依据：§6.2.8.1.18 步骤 1(c)（印刷页 84）。

本条不定义 MEPC 3 分支、全局紧急状态清除或取消紧急优先级的流程。注给出 TS 24.380 §9.2.2 的预建立释放作为可适用情形，未将本条限定为预建立会话。

另读：[通话继续时取消紧急优先级](private-downgrade.md)

[原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=85) · [结构化记录](private-emergency-call-release-reset.json)
