# 主叫侧参与功能拒绝按需聊天组呼时，怎样区分 486 中的 103 和 102？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.3.1.1。主叫侧参与功能处理指向聊天组、业务正文中 `<session-type>` 为 `chat` 的 SIP INVITE。**103 看同时组呼数，102 看同时归属的组数。** 两者都出现在按 §4.4 填写的 `Warning` 头中，不能仅凭 SIP 486 断定是通话数过多。

| 检查 | 何时回 486 |
|---|---|
| 同时组呼数 N6（步骤 5） | 须按用户配置档 `<MCPTT-group-call>` 下的 `<MaxSimultaneousCallsN6>` 检查（配置档见 TS 24.484）。若已**超过**上限，须回 486，警告文本为 `103 maximum simultaneous MCPTT group calls reached`。未超限则继续。警告文本用 *reached*，触发条件原文用 *exceeded*。 |
| 同时组归属数 N2（步骤 6、7） | 按 §9.2.2.2.11 判断用户未归属请求中 `<mcptt-request-uri>` 或 `<associated-group-id>` 标识的组时，须按 §9.2.2.2.12 执行隐式归属。**已执行且因用户已有 N2 个同时归属而失败**，才由步骤 7 要求回 486，警告文本为 `102 too many simultaneous affiliations`，并停止其余步骤。N2 取自相应用户配置档的 `<Common>` → `<MaxAffiliationsN2>`；它是用户可同时归属的组总数（注 4 引用 TS 23.379）。 |

**优先呼叫的例外是可选的。** 前提相同：来件的紧急指示或紧迫险情指示为 `true`，且按 §6.3.2.1.8.1 已获准发起优先呼叫。注 3 说明，本地策略可对该用户的同时会话数上限作例外处理。注 5 针对 N2：可按本地策略允许例外，也可撤销该用户一项较低优先级的归属，为新归属腾出位置。这里没有要求每次遇到优先呼叫都撤销已有归属。

[先查身份、发起权限和媒体等入口检查](chat-pf-orig-invite-admission-and-identity.md)。若继续处理，见[没有 associated-group-id 时如何选控制功能](chat-pf-controlling-psi-and-trust-boundary.md)。[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.3.1.1 步骤 5–7 及注 3–5。
