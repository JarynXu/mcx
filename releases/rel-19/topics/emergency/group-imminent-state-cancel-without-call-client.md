# 没有进行中的组呼，MCPTT 客户端怎样取消组迫近危险状态？

**目标预安排组没有正在进行的通话时，取消的是组的迫近危险状态，不是挂断。** 在网 MCPTT 用户请求取消，客户端走本条的 SIP `MESSAGE`；注 1 假定这条消息在对话外发送。这不是已有组呼中走 `re-INVITE` 的取消。[TS 24.379 V19.4.0 §10.1.6.1 与 §10.1.6.2.1 开头、注 1，印刷页 377](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=378)。

## 客户端先核对取消许可

本版第 1 项同时引用 `6.2.8.1.A` 和 `6.2.8.1.10`。在本版目录和正文未找到与 `6.2.8.1.A` 同号的条款，不能补成其他节号。能核到的 §6.2.8.1.10 在主叫用户 MCPTT ID 对应的用户配置中检查 `ruleset/allow-cancel-imminent-peril`：`true` 判为获准，`false` 判为未获准。该 helper 没写缺项怎么判；也不能靠这一个 `true` 补上未定位的另一条。**判为未获准时，客户端宜提示用户，必须跳过本条其余步骤。**[§10.1.6.2.1 第 1 项，印刷页 377](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=378)；[§6.2.8.1.10 第 1–2 项，印刷页 80](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=81)。

## 发起端 MESSAGE：地址、组和终端分别填

| 写在哪 | 写什么 |
| --- | --- |
| SIP 请求行 `Request-URI` | 为该用户服务的参与 MCPTT 功能（PF）的公共服务身份（PSI）。 |
| `P-Preferred-Identity` | 可带发起者的公共用户身份，不是 PF 的 PSI。 |
| `mcptt-info+xml` 正文的 `mcptt-request-uri` | 目标 MCPTT 组身份。 |
| 同一正文的 `imminentperil-ind`、`mcptt-client-id` | 显式写 `false` 和**发起客户端的 MCPTT client ID**。 |
| 同一正文的 `anyExt/functional-alias-URI` | 客户端需要携带活动的功能别名时，放所用别名的 URI。 |

`P-Preferred-Service` 用 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；`Accept-Contact` 的 `g.3gpp.icsi-ref` 同样取这个 ICSI，带 `require` 与 `explicit`。完整正文类型是 `application/vnd.3gpp.mcptt-info+xml`，以上 XML 字段在 `mcpttinfo/mcptt-Params` 下。注 2 把已激活别名的获知指向 §9A.2.1.3。[§10.1.6.2.1 第 2–6 项及注 2，印刷页 377](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=378)。

**先把本端组状态置为 MIG 3（等待取消），再发 MESSAGE。** 对这条 MESSAGE 实际收到 **2xx** 就置 **MIG 1（无迫近危险）**；收到 **4xx、5xx 或 6xx** 就置 **MIG 2（处于迫近危险）**。这里没有列 3xx、超时或 MIGC 的状态转换，也不能拿其他事务的响应代入。[§10.1.6.2.1 第 7–8 项与 2xx 段，印刷页 377](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=378)；[同条 4xx／5xx／6xx 段，印刷页 378](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=379)。

## 收通知的客户端：改状态与回 200 分开

客户端进入 §10.1.6.2.2，是收到了该条点名的**终接客户端迫近危险状态变更通知**，用途是取消。若该 `MESSAGE` 含 `application/vnd.3gpp.mcptt-info+xml` 正文，且其中 `imminentperil-ind` 明确为 `false`，客户端**宜**显示取消提示，从正文的 `mcptt-calling-group-id` 读组身份、显示 `mcptt-calling-user-id` 所给身份；并**须**将本端组状态置为 **MIG 1**。

第 2、3 项另要求生成 SIP `200 OK` 并向 PF 发送，不把第 1 项的正文和 `false` 条件写作回 200 的条件。若已进入本条但第 1 项条件不成立，不能由本条认定已显示提示或已改状态；这也不是让客户端给任意缺正文或无关的 `MESSAGE` 回 200 的判定规则。[§10.1.6.2.2 第 1–3 项，印刷页 378](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=379)。

发起端收到自己这笔请求的 2xx，和终接客户端对通知回 200，是两件事；前者不证明后者已发生，也不证明所有人已更新。这里只核客户端；PF 与 CF 的处理另读其各自程序。 发起和终接 PF 的逐段处理见[参与功能处理](group-imminent-state-cancel-without-call-pf.md)。若实际有进行中的通话，查[已有组呼的迫近危险取消](group-imminent-request-feedback.md)；若取消的是紧急告警，查[独立 MESSAGE 告警取消](standalone-alert-cancellation.md)。
