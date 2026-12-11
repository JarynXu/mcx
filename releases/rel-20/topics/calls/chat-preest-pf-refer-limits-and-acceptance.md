# 预建立聊天组呼的 REFER 何时回 486、何时回 403？最后生成的 200 确认了什么？

3GPP TS 24.379 V20.1.0（Rel‑20，Stage 3）§10.1.2.3.2.1。以下是参与 MCPTT 功能在[识别主叫、检查本地聊天组呼权限](chat-preest-pf-refer-entry-and-identity.md)后的处理。**两种 486 数的不是同一件事：103 数同时组呼，102 数同时归属的组。**

| 顺序 | 检查和结果 |
|---|---|
| 步骤 6：同时组呼数 N6 | 须查 MCPTT 用户配置档（TS 24.484）中 `<MCPTT-group-call>/<MaxSimultaneousCallsN6>`。若同时组呼数已**超过**上限，须回 **486**，按 §4.4 在 `Warning` 中填写 `103 maximum simultaneous MCPTT group calls reached`，停止。原文的触发条件是 *exceeded*，警告文本用 *reached*。 |
| 步骤 7–8：验证指示、判断授权 | `application/vnd.3gpp.mcptt-info+xml` 正文只要**带有** `<emergency-ind>` 或 `<imminentperil-ind>`，就须按 §6.3.2.1.8.3 验证；这一步没要求值为 `true`。接下来的拒绝分支才看值：紧急组呼或紧迫险情组呼的相应指示为 `true` 却未经 §6.3.2.1.8.1 授权，或紧急告警的 `<alert-ind>` 为 `true` 却未经 §6.3.2.1.8.2 授权，均须回 **403** 并停止。步骤 8 未指定前面步骤 4 的 108 警告文本。 |
| 步骤 9–10：同时归属数 N2 | 按 §9.2.2.2.11 判断用户未归属 REFER 所指的组或该业务正文 `<associated-group-id>` 所指的组时，须按 §9.2.2.2.12 执行隐式归属。若已执行，却**因为用户已有 N2 个同时归属而失败**，须回 **486**，按 §4.4 在 `Warning` 中填写 `102 too many simultaneous affiliations`，停止。N2 取自相应用户配置档 `<Common>/<MaxAffiliationsN2>`，是用户可同时归属的组总数（注 4）。 |

**优先呼叫的例外要满足两个条件：**REFER 的紧急或紧迫险情指示为 `true`，而且已按 §6.3.2.1.8.1 获准发起优先呼叫。这时本地策略可对同时会话数上限作例外处理（注 3）。对 N2，注 5 允许本地策略放宽上限，也提出另一种做法：撤销用户一项优先级较低的归属，给新归属腾位置。两者都不是必须执行的动作。

通过检查后，步骤 11 要求参与功能按 TS 24.229 **为这条 REFER 生成最终 SIP 200 OK**。这里说的是生成响应，不是此刻已发送，更不是下游 INVITE 得到 200 或媒体已接通。

步骤 12 另管 REFER 的隐式订阅：若来件带 `Refer-Sub: false` **且** `Supported` 含 `norefersub`，参与功能须**不建立隐式订阅**（TS 24.229、RFC 3515 经 RFC 6665 更新、RFC 4488）。缺一项时，不能据此反推一定建立订阅。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.3.2.1 步骤 6–12、注 3–5。对照：[按需 INVITE 的两种 486](chat-pf-orig-invite-call-and-affiliation-limits.md)。
