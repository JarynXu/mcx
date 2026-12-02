# 优先组呼收到释放请求：复位范围与状态编号冲突

TS 24.379 V19.4.0 §6.2.8.1.17，印刷页 84；限 MCPTT 组会话正在建立或进行中，且收到紧急组呼或 imminent peril 组呼的释放请求。

## 两个 requested 分支

**紧急组呼请求待决：呼叫状态回到 MEGC 1。** 紧急组呼状态为 MEGC 2（emergency-call-requested）。 须将呼叫状态设为 MEGC 1；该组若为 MEG 4，须将该组的 MEG 设为 MEG 1。紧急告警若为 MEA 2，须将 MEA 设为 MEA 1。后两项不互为前提。（TS 24.379 V19.4.0 §6.2.8.1.17，步骤 1(a)–(c)）

**Imminent peril 组呼请求待决：呼叫状态回到 MIGC 1。** Imminent peril 组呼状态为 MIGC 2（imminent-peril-call-requested）。 该组若为 MIG 4，须将该组的 MIG 设为 MIG 1；须将呼叫状态设为 MIGC 1。步骤 2(a) 的条件文字写的是“group call state”，用的状态码却是 MIG 4，动作也明确设置组状态 MIG 1；不要改成 MIGC 4。（TS 24.379 V19.4.0 §6.2.8.1.17，步骤 2(a)–(b)）

## Granted 分支的状态编号不一致

**Granted 分支文字明确要复位呼叫状态，编号有冲突。** 对照本条步骤 3、4 与前一条的 granted 状态。 本条把 granted 写成 MEGC 2 和 MIGC 2，并分别复位到 MEGC 1 和 MIGC 1；§6.2.8.1.16 将 granted 写成 MEGC 3 和 MIGC 3。步骤 4 对 MIGC 1 的英文标签也比步骤 2(b) 少了 gc，状态码相同。按原文区分状态名称和编号，不替规范消除冲突。（TS 24.379 V19.4.0 §6.2.8.1.17、§6.2.8.1.16，步骤 3–4、§6.2.8.1.16 的 1(a)(ii)、2(a)(i)）

## 适用边界

本条的 granted 状态编号与相邻条款冲突，不能据此把 MEGC 3 或 MIGC 3 写成无歧义的触发条件，也不能把步骤 3、4 的复位扩大到该组的优先级或紧急告警。注给出 TS 24.380 §9.2.2 的预建立会话释放为可适用情形，不将本条限定于该路径。

来源：[TS 24.379 V19.4.0原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=85)。

## 相关主题

- [紧急私呼释放用的是另一套状态](private-emergency-call-release-reset.md)
- [预建立组呼怎样进入 granted](preestablished-priority-group-call-reinvite-result.md)
