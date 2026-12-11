# 在网紧急私呼中，谁能撤销紧急状态？撤销请求带什么？

撤销的是**这通带话权私呼的紧急状态**，不等于挂断，也不一定连同紧急告警一起撤销。按需会话和预建立会话都适用。

客户端按 TS 24.229 的 UE 会话程序构造 SIP re-INVITE。它先用主叫用户的 MCPTT ID 找到用户配置：只有 `ruleset` 中的 `allow-cancel-private-emergency-call` 为 `true`，才视为有权撤销。无权时宜告知用户，**必须跳过余下步骤，因此不会发出这个请求**。

## 哪些状态和字段跟着变？

请求必须带 `application/vnd.3gpp.mcptt-info+xml`。§11.1.1.2.1.4 步骤 2、3 分别引用本人和他人的告警处理规则；连带撤销告警是可选项。以下是两条引用规则的区别：

| 谁来撤销，想撤销什么 | 客户端构造 re-INVITE 时的动作 |
|---|---|
| 发起人撤销已获准的紧急私呼，当前无告警（MEPC 3、MPEA 1） | 写 `emergency-ind=false`，清除 MCPTT 紧急状态，把私呼优先级置为 MEPP 3（等待取消）。 |
| 发起人原有告警（非 MPEA 1），但只要求撤销已获准私呼的紧急状态 | 也写 `emergency-ind=false`、设 MEPP 3；**MCPTT 紧急状态保持**。§6.2.8.3.6 在这一分支把已获准写作 `MEPPC 3`，其余相关分支写作 `MEPC 3`。 |
| 发起人要求同时撤销已获准的紧急私呼及告警（MEPC 3、非 MPEA 1） | 写 `emergency-ind=false`。按 §6.2.8.3.1.3 有权撤销告警时，还须写 `alert-ind=false` 并设 MPEA 4（等待撤销告警）；若无此权限，宜告知用户。此分支仍须设 MEPP 3 并清除 MCPTT 紧急状态。 |
| 紧急私呼发起人以外的用户撤销该私呼的紧急状态 | 写 `emergency-ind=false`，设 MEPP 3。如果还要求撤销这通私呼关联的、另一用户发起的告警，且有撤销该告警的权限，须同时写 `alert-ind=false` 和 `originated-by`。后者填**告警发起人**的 MCPTT ID，不填执行撤销者的 ID。 |

## SDP、话权和位置

须带 `Resource-Priority`，按 §6.2.8.3.3 填写；SDP offer 使用**当前已建立的媒体参数**。撤销条款的注 1 在这里把预建立会话写成与“组呼”关联，并预期所报 MCPTT 语音流和媒体话权控制实体的媒体描述段与既有协商一致。这是注中文字，并未把本条撤销对象改成组呼，也不要求整份 SDP 字节相同。

若需要隐式话权请求，须按 §6.4 指示。此时，若主叫用户配置 `ruleset` 的 `allow-location-info-when-talking=true`，须带 `application/vnd.3gpp.mcptt-location-info+xml`，其中 `location-info` 根元素包含 `Report`。与[私呼升级](private-call-emergency-upgrade.md)不同，撤销步骤没列出“尚未含位置信息”这个条件。按 TS 24.229 发出请求后，要[收到响应才按相应分支更新状态](private-call-emergency-cancel-responses.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.4 请求步骤 1–7、注 1；§6.2.8.3.1.2（撤销权限）、§6.2.8.3.6（本人撤销）、§6.2.8.3.8（第三方撤销）。
