# 谁能把离网紧急或紧迫险情组呼降为基本组呼？终端要发什么？

**原来升级这通呼叫的用户可以提出降级；有相应取消权限的授权用户也可以。** 两条路径都直接回到 **T2（基本组呼进行中）**。结束的是紧急或紧迫险情这个呼叫类型，不是整通组呼。

| 降级前的类型状态 | 除升级者外，授权用户的配置档必须有哪项，且值为 true | 客户端发送 | 发送后 |
|---|---|---|---|
| T1：紧急组呼 | `/<x>/<x>/Common/MCPTTGroupCall/EmergencyCall/CancelMCPTTGroup` | `GROUP CALL EMERGENCY END` | 停 TFG13，置 CFG11 为 1，启动 TFG11，进入 T2 |
| T3：紧迫险情组呼 | `/<x>/<x>/Common/MCPTTGroupCall/ImminentPerilCall/Cancel` | `GROUP CALL IMMINENT PERIL END` | 停 TFG14，置 CFG12 为 1，启动 TFG12，进入 T2 |

**谁改了类型，不一定是谁发起了呼叫。** 收到上述用户的降级指示后，客户端先把保存的当前类型设为 `BASIC GROUP CALL`，把 ProSe 逐包优先级设为 TS 24.483 对应的离网基本组呼值，再把**当前 UTC 时间和自己的 MCPTT 用户 ID**保存为最近一次类型变更的时间和用户。

随后客户端生成表中的 END 消息（紧急：§15.1.15；紧迫险情：§15.1.14）。其中**呼叫标识、发起用户的 MCPTT ID、MCPTT 组 ID**取自基本呼叫控制状态机所关联呼叫的保存值；**最后变更时间、最后变更用户**取自刚保存的两项记录。按 §10.2.1.1.1 发送后，才执行表中的停表、置数、启表和状态切换。

[已经在 T2，为什么还会再发 END？](off-network-call-type-end-retransmission.md) · [对端收到 END 和本地超时有什么不同？](off-network-call-type-end-receive-or-timeout.md)

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.2.3.4.8.1、§10.2.3.4.8.4，各条入口及步骤 1–10。
