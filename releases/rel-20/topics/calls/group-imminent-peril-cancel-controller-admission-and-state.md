# 组内没有通话时，控制功能何时拒绝撤销紧迫险情？获准后清哪份缓存？

控制 MCPTT 功能（CF）收到修改组紧迫险情状态的 SIP MESSAGE 时，先检查资源、业务标识和撤销权限。这里处理的是**组内没有正在进行的 MCPTT 会话**时的组状态变更。对于通话中的 re-INVITE，另见[预安排组呼的撤销流程](cf-imminent-peril-cancel-authorization-and-state.md)。

| 条件 | 控制功能怎样处理 |
|---|---|
| 资源不足，无法处理请求；或存在拥塞风险 | 可以回 SIP 500 拒绝。回 500 时可以按 RFC 3261 带 `Retry-After`；不据此拒绝则继续。 |
| 入站 `Accept-Contact` 缺少值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` 标签 | 必须回 SIP 403，并跳过剩余步骤。 |
| 组紧迫险情撤销请求未经授权 | 必须按 TS 24.229 回 SIP 403 拒绝。 |

**怎样读权限依据？** 本版步骤 3 同时引用 §6.3.3.1.13.B 和 §6.3.3.1.13.6，但本文档没有编号为 §6.3.3.1.13.B 的正文标题。可核实的 .13.6 规定：若入站 MCPTT 信息正文的 `<imminentperil-ind>` 为 `false`，按主叫用户的 MCPTT ID 查其配置档；`<ruleset>` 内的 `<allow-cancel-imminent-peril>` 为 `true` 表示获准撤销**紧迫险情呼叫**，为 `false` 或缺省表示未获准。本版另有 §6.3.3.1.13.13，规定控制功能按本地策略判定**组状态**撤销权限；它不是步骤 3 印出的条号。不能用 .13.13 静默替换 .13.B，也不能把配置档开关单独当成步骤 3 的完整授权算法。

**通过检查后要改三处信息。** CF 把该组进行中的紧迫险情状态设为 `false`；缓存“这名用户已撤销该组尚未解除的紧迫险情状态”；清空缓存中**所有曾触发该组状态置为 `true` 的用户的 MCPTT ID**。清的是该组的触发者记录，不是成员名单，也不只是删掉发起撤销者的 ID。

[发起端怎样构造撤销请求](group-imminent-peril-cancel-client-request.md)；[控制功能随后通知谁、何时回 200](group-imminent-peril-cancel-controller-delivery-and-reply.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.6.1、§10.1.6.4.1.1 引句和步骤 1–5；授权条号的对照见 §6.3.3.1.13.6、§6.3.3.1.13.13。
