# 预安排组呼中收到 re-INVITE：客户端怎样更新紧急、紧迫险情和告警状态？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.6。MCPTT 客户端在已有预安排组呼中收到 SIP re-INVITE；本节明说同时适用于按需会话和预建立会话。以下四个状态分支分别检查 `application/vnd.3gpp.mcptt-info+xml` 正文中 `<mcpttinfo>` → `<mcptt-Params>` 下的指定元素和值。宜显示（should）是界面提示建议；须（shall）是规范要求。

## 紧急标志为 true：宜提示用户；三个状态必须更新

收到的 MCPTT 信息正文中，`<emergency-ind>` 为 `true`。

宜显示紧急组呼发起人的 MCPTT ID，并提示这是紧急组呼。若 `<alert-ind>` 也为 `true`，还宜显示紧急告警提示及相关信息。无论是否满足这个附加条件，都须将紧急组状态设为 `MEG 2: in-progress`，紧迫险情组状态设为 `MIG 1: no-imminent-peril`，紧迫险情组呼状态设为 `MIGC 1: imminent-peril-gc-capable`。（§10.1.1.2.1.6；适用会话与接收引导句；步骤 1)a)–e)）

## 紧迫险情标志为 true：宜显示发起人，须更新紧迫险情组状态

收到的 MCPTT 信息正文中，`<imminentperil-ind>` 为 `true`。

宜显示紧迫险情组呼发起人的 MCPTT ID，并提示这是紧迫险情组呼；须将紧迫险情组状态设为 `MIG 2: in-progress`。步骤 2) 自己列出条件，没有沿用初始 INVITE 流程的 otherwise。（§10.1.1.2.1.6；步骤 2)a)–b)）

## 紧急标志为 false：紧急组状态复位，组呼状态要看原值

收到的 MCPTT 信息正文中，`<emergency-ind>` 为 `false`。

宜显示撤销紧急组呼的用户的 MCPTT ID；须将紧急组状态设为 `MEG 1: no-emergency`。只有组的紧急组呼状态原为 `MEGC 3: emergency-call-granted` 时，本步骤才要求将它改为 `MEGC 1: emergency-gc-capable`。两项状态动作都不依赖告警撤销标志。（§10.1.1.2.1.6；步骤 3)a)、3)c)–d)；对照 3)b) 的嵌套条件）

## 撤销告警：要区分撤销人、告警发起人和接收人

在 `<emergency-ind>` 为 `false` 的分支内，`<alert-ind>` 也为 `false`。

宜提示告警已撤销，并显示撤销告警的用户的 MCPTT ID。若收到的 MCPTT 信息正文还含 `<originated-by>`，则宜另行显示其中的告警发起人 ID；若该 ID 就是本机接收用户的 MCPTT ID，才在这个分支把本机紧急告警状态设为 `MEA 1: no-alert`（必须）。显示撤销提示本身，并不要求每个接收者都清除自己的告警。（§10.1.1.2.1.6；步骤 3)b)i)、3)b)ii)A)–B)）

## 紧迫险情标志为 false：提示撤销人，复位两个状态

收到的 MCPTT 信息正文中，`<imminentperil-ind>` 为 `false`。

宜显示撤销紧迫险情组呼的用户的 MCPTT ID；同一步的另一项显示内容，原文仍写的是“这是紧迫险情组呼”的指示。须将紧迫险情组状态设为 `MIG 1: no-imminent-peril`，将紧迫险情组呼状态设为 `MIGC 1: imminent-peril-gc-capable`。（§10.1.1.2.1.6；步骤 4)a)–c)）

## 须接受 re-INVITE；检查资源优先级；响应 Contact 带两个特性标记

客户端执行收到 re-INVITE 后的通用请求和响应处理。

须检查请求是否含 `Resource-Priority`；若有，可据该头字段采取其他动作，具体动作不在本规范范围内。客户端须按 TS 24.229 [4] 接受请求、生成 SIP 200（OK）。该响应的 `Contact` 须同时携带 `g.3gpp.mcptt` 和 `g.3gpp.icsi-ref`；后者含值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。（§10.1.1.2.1.6；步骤 5)–8)）

## 两种会话都要返回 SDP answer，依据不同

客户端为收到的 re-INVITE 中的 SDP offer 生成 SIP 200（OK）响应。

按需会话：200 中须带 SDP answer，按 TS 24.229 [4] 和本规范 §6.2.2 的补充说明生成。预建立会话：200 中也须带 SDP answer，按 TS 24.229 [4]、基于该会话已协商的参数生成。注说明，预建立会话的语音流和媒体话权控制实体这两个媒体级段落预期与已协商内容相同；不是要求整个 SDP 原样复制。客户端须按 TS 24.229 [4] 向 MCPTT 服务器发送 200，并按 TS 24.380 [5] 与媒体面交互。（§10.1.1.2.1.6；步骤 9)–10) 和紧随的 NOTE；步骤 11)–12)）

## 适用边界

这是收到 re-INVITE 的处理，不是收到初始 INVITE 的接听流程。四个编号条件写的是明确的 true 或 false，不能把缺少元素当作 false；本节没有给彼此冲突的标志规定优先级。撤销紧急或紧迫险情状态不等于结束组呼。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照首次收到 INVITE 时的接听、提示与状态处理。](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
- [了解预建立会话与之后使用的媒体之间的关系。](on-network-pre-established-session-setup-and-media-activation.md)
- [区分组呼优先状态变化与预建立会话自身的修改或释放。](pre-established-session-modification-and-release.md)
- [查客户端怎样发起优先状态升级](upgrade-ongoing-prearranged-mcptt-group-call-to-emergency-or-imminent-peril.md)
- [对照发送方收到紧急撤销应答后的本地状态](handle-prearranged-group-emergency-cancel-response-at-client.md)
