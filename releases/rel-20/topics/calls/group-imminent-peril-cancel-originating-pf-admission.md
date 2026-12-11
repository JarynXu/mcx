# 组里没有通话时，发起侧参与功能怎样判断能否转交紧迫险情撤销请求？

组的紧迫险情状态仍在生效，但组内没有正在进行的 MCPTT 会话。用户发起撤销后，先接收 SIP `MESSAGE` 的是为其服务的参与 MCPTT 功能（PF），不是组的控制功能。

入站 `Request-URI` 是这个 PF 的公共业务标识（PSI）。按 §6.3.1.3，发往发起侧 PF 的 MESSAGE 若有 `Content-Type: application/vnd.3gpp.mcptt-info+xml`，且正文的 `<mcpttinfo>/<mcptt-Params>` 下有 `<imminentperil-ind>`，就符合这里的“状态变更请求”识别项。这个识别项看**元素是否存在**；[发起客户端在撤销时将它填为 `false`](group-imminent-peril-cancel-client-request.md)。

| 发起侧 PF 检查什么 | 收到请求后怎么处理 |
|---|---|
| 资源不足以处理请求，或有拥塞风险 | **可**用 SIP 500 拒绝，跳过后续处理。拒绝时可按 RFC 3261 附 `Retry-After`；两者都不是强制。 |
| 谁在请求撤销 | PF **须**用入站 `P-Asserted-Identity` 中的公共用户标识查发送用户的 MCPTT ID。两者在业务授权时绑定；找不到绑定或绑定已过期，须回 SIP 404，在 `Warning` 带 `141 user unknown to the participating function`，不再继续。 |
| 发送用户在该客户端上是否已归属目标组 | 按 §9.2.2.2.11 判定。找到对应的组记录时，`affiliating`、`affiliated` 均按已归属处理，`deaffiliating`、`deaffiliated` 均按未归属处理。未归属时 PF **须**用 SIP 403 拒绝；这一步没有指定 Warning 文本。 |

组归属是发起侧 PF 的判断；[客户端发送前检查用户是否有撤销权限](group-imminent-peril-cancel-client-request.md)是另一项检查。通过本节检查后，见[怎样按组寻址、转交 MESSAGE 并回复客户端](group-imminent-peril-cancel-originating-pf-forward-and-reply.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.6.3.1.1 入口、步骤 1–4 和注 1；适用范围见 §10.1.6.1，消息识别见 §6.3.1.3，发起客户端的撤销权限和指示值见 §10.1.6.2.1，归属判定见 §9.2.2.2.11。
