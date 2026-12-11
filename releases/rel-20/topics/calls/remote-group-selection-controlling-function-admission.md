# 远程改选 MCPTT 组时，控制功能什么时候拒绝，什么时候要求目标用户先归属？

控制 MCPTT 功能会收到两种 SIP MESSAGE：一条传**改选请求**，另一条传**改选结果**。两者都是 SIP 请求，都要过资源、业务标识和组用途检查。只有改选请求才走下面的用户归属检查。

| 条件，按条款顺序 | 控制功能怎么处理 |
|---|---|
| 因资源不足而无法处理，或存在拥塞风险 | **可以**回 `500`；回 500 时**可以**按 RFC 3261 带 `Retry-After`。不拒绝则继续。 |
| 入站 `Accept-Contact` 未含 `g.3gpp.icsi-ref` 标签及其指定值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` | **必须**回 `403`，不再处理。 |
| 组文档的 `<list-service>` 内有 `<preconfigured-group-use-only>`，且值为 `true` | **必须**回 `403`，带第 4.4 条的 Warning 文本 `167 call is not allowed on the preconfigured group`，不再处理。 |

**未归属不等于没资格。** 步骤 3 匹配 MCPTT 信息体 `mcpttinfo/mcptt-Params/anyExt/request-type` 的值 `group-selection-change-request`。控制功能按 §6.3.6 判断：入站资源列表 `resource-lists/list/entry@uri` 指定的用户，是否已归属入站 MCPTT 信息体 `<mcptt-request-uri>` 指定的组。

- **已归属**：不用因未归属再查资格。若继续发请求，步骤 8a 不要求为该用户加 `<affiliation-required>true</affiliation-required>`。
- **未归属、无资格**：控制功能须按 §9.2.2.3.8 核对归属资格；认定无资格后须回 `403`，在 Warning 中带 `120 user is not affiliated to this group`，不再处理。
- **未归属、有资格**：不因未归属而拒绝。控制功能在发往目标侧的改选请求中，将 MCPTT 信息体 `mcpttinfo/mcptt-Params/anyExt/affiliation-required` 置为 `true`。这是要求目标先归属，不是控制功能已经替用户入组。条款没有要求在其他情况下补一个 `false`。

定位字段时，§10.1.4.4 步骤 3 明写了 `<anyExt>`；[发起客户端](remote-group-selection-client-request-and-outcome.md)的 §10.1.4.2.1 步骤 2d 只在 `<mcptt-Params>` 下列出 `<request-type>`，没有写这层。前者是控制功能的接收条件，不能据后者推定控制功能必须兼容两种写法。

上游还有[发起侧参与功能自己的准入检查](remote-group-selection-originating-pf-admission.md)。控制功能放行后，见[出站 MESSAGE 的三个地址及 SIP 回应](remote-group-selection-controlling-function-route-and-reply.md)。目标客户端如何处理先归属再换组，见[目标端的归属和改选](remote-selected-group-target-affiliation-and-change.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.4 引句及步骤 1–3、8a；发起客户端的字段表述见 §10.1.4.2.1 步骤 2d。
