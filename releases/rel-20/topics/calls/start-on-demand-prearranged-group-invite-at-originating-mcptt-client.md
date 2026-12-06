# 按需预安排组呼：客户端何时停下？初始 INVITE 寻址到谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.1。对象是发起在网按需预安排组呼的 MCPTT 客户端；本页覆盖用户请求产生后的组配置检查及初始 SIP INVITE 步骤 1)–13)。

## 先查组文档，提示是建议，停止是要求

MCPTT 用户请求建立预安排组会话。

客户端须检查组文档的 `<list-service>` 中是否有 `<preconfigured-group-use-only>`。该元素存在且值为 `true` 时，客户端宜提示用户此组不允许呼叫，并须跳过本流程余下步骤。未触发这项限制时，按 TS 24.229 [4] 的 UE 发起会话流程及本节细则生成初始 SIP INVITE。（§10.1.1.2.1.1；入口段、条件下 1)–2)；紧接其后的 initial SIP INVITE 生成段）

## 区分用户请求的呼叫类型与既有紧急状态

客户端构造这条初始 INVITE。

用户请求紧急组呼，或者发起预安排组呼时 MCPTT 紧急状态已设置，客户端都须遵循 §6.2.8.1.1。用户请求紧迫险情（imminent peril）组呼，须遵循 §6.2.8.1.9；请求广播组呼，须遵循 §6.2.8.2。（§10.1.1.2.1.1；INVITE 步骤 1)–3)）

## Contact 写能力标签，两个 Accept-Contact 分别列条件

初始 INVITE 需要标明 MCPTT 业务与媒体特性。

Contact 须含 `g.3gpp.mcptt` 和 `g.3gpp.icsi-ref` 两个媒体特性标签，后者的值是 MCPTT 的 ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`（RFC 3840 [16]）。另外须有两个 Accept-Contact：一个带 `g.3gpp.mcptt`，另一个带取同一 ICSI 值的 `g.3gpp.icsi-ref`；两者各自都带 `require` 和 `explicit`（RFC 3841 [6]）。P-Preferred-Service 也须携带这个 ICSI，编码按 TS 24.229 [4]，头字段按 RFC 6050 [9]。（§10.1.1.2.1.1；INVITE 步骤 4)–7)）

## 会话定时器：建议带哪些项？哪种写法是必须的？

客户端配置初始 INVITE 的会话定时器头字段。

Supported 宜带 `timer` 选项标签；也宜按 RFC 4028 [7] 加入 Session-Expires。建议省略 Session-Expires 的 `refresher` 参数；若写出该参数，值必须为 `uac`。（§10.1.1.2.1.1；INVITE 步骤 8)–9)）

## Request-URI 写参与功能的服务标识，用户身份另有可选头

客户端为初始 INVITE 选择请求目标和身份字段。

Request-URI 必须是标识服务该用户的参与 MCPTT 功能的公共服务标识（PSI）。注 1 说明客户端配置有这个 PSI。客户端可以另带 P-Preferred-Identity，其中是按 TS 24.229 [4] 指定的公共用户标识；这不是用来填写请求目标的字段。（§10.1.1.2.1.1；INVITE 步骤 10)、注 1、步骤 11)）

## 看本组的紧急或紧迫险情状态，决定是否必须带 Resource-Priority

客户端检查此组的状态，而不是只看用户此次请求的呼叫类型。

本组紧急状态为 `MEG 2: in-progress` 或 `MEG 4: confirm-pending`，须带 Resource-Priority 并遵循 §6.2.8.1.2。本组紧迫险情状态为 `MIG 2: in-progress` 或 `MIG 4: confirm-pending`，须带同一头字段并遵循 §6.2.8.1.12。两步引用的是不同流程，不能把 MEG 和 MIG 当作同一状态。（§10.1.1.2.1.1；INVITE 步骤 12)–13)，区别于步骤 1)–3) 的呼叫类型分支）

## 适用边界

这些是构造请求的规则，不代表请求已送达或被接受。Request-URI 是逻辑目标，不等于网络下一跳；有 Resource-Priority 头也不等于已获得无线资源或已经抢占其他呼叫。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照业务要求：在网呼叫的优先接入与抢占有什么区别？](on-network-call-access-priority-and-preemption.md)
- [对照另一种会话：预建会话怎样协商和激活媒体？](on-network-pre-established-session-setup-and-media-activation.md)
- [对照在网和离网组呼的条款范围](find-mcptt-group-call-procedures-by-network-and-call-type.md)
- [查 INVITE 正文、SDP 和隐式话权条件](compose-on-demand-prearranged-group-invite-body-at-client.md)
