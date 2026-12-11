# 按需带话权私呼的首个 INVITE 发给谁？先接先通候选和话权放在哪里？

把 SIP 路由和业务寻址分开看：初始 INVITE 先发给服务主叫的参与 MCPTT 功能。究竟呼谁，要读消息体中的资源列表；先接先通（first-to-answer）是否获准，则要先看主叫的用户配置。

**适用范围：** Rel‑20，TS 24.379 V20.1.0，Stage 3。在网、按需建呼、有话权控制；角色为发起侧 MCPTT 客户端。

### 发给服务主叫的参与功能

用户请求建立私呼，或客户端接受了私呼转接或转发请求时，客户端须按 TS 24.229 的 UE 发起会话流程生成初始 SIP INVITE，把 `Request-URI` 设为服务该用户的参与 MCPTT 功能的公共服务身份（PSI），按本条完成适用步骤后向 MCPTT 服务器发送。它不是被叫清单中的 MCPTT ID。

### 先接先通未获准就退出

**条件：** MCPTT 用户请求发起先接先通呼叫。

若 MCPTT 用户配置文档的 ruleset 没有 `allow-request-first-to-answer-call`，或它为 false，客户端须通知用户并退出本流程。不能把配置缺失当成允许。

### 紧急呼叫：检查请求授权和当前状态

若用户要求紧急私呼，或发起私呼时 MCPTT 紧急状态已置位，客户端按 §6.2.8.3.1.1 判断授权：已授权须执行 §6.2.8.3.2；未获准则宜告知用户无权发起紧急私呼。另在发包前，若紧急私呼状态为 MEPC 2 或 3，或本次私呼紧急优先级状态为 MEPP 2，则须执行 §6.2.8.3.3。步骤 3 未像先接先通权限检查那样明定“退出”。

### 四处服务标识，另有可选主叫身份

Contact 须同时带 `g.3gpp.mcptt` 和 `g.3gpp.icsi-ref`，后者的值为 MCPTT ICSI（`urn:urn-7:3gpp-service.ims.icsi.mcptt`）。`Accept-Contact` 对这两个特征各自要求 require、explicit；其中 `g.3gpp.icsi-ref` 仍指同一 ICSI。`P-Preferred-Service` 须携带该 ICSI；`P-Preferred-Identity` 则可携带公共用户身份，不是必填。

### 被叫放在资源列表，会话类型放在业务消息体

普通私呼须在 `application/resource-lists+xml` 中写入被叫用户的 MCPTT ID 或要呼叫的功能别名；先接先通须写入候选用户的 MCPTT ID 列表，或要呼叫的功能别名。`application/vnd.3gpp.mcptt-info+xml` 的 `mcpttinfo/mcptt-Params` 中，`session-type` 分别为 private 和 `first-to-answer`。以功能别名为本次目标时，在 `anyExt` 中把 `call-to-functional-alias-ind` 设为 true；转发另有专门规则。

### 主叫使用的别名、被叫别名和申请的优先级分开写

普通发起和先接先通的 mcptt-info 均规定：需要包含当前使用的活动功能别名时，在 `anyExt` 的 `functional-alias-URI` 写其 URI；用户申请了应用优先级时，`user-requested-priority` 取用户给的值。活动别名按 §9A.2.1.3 获知；它和“本次目标是别名”的指示不同。发起私呼所依据的入站 MESSAGE 若带 `called-functional-alias-URI`，步骤 14c(ii)D 要求把该值复制到 INVITE 对应的 `anyExt`。

### SDP 提供话权媒体流；位置报告另有三道条件

须按 TS 24.229 与 §6.2.1 携带 SDP offer，其中有拟提供的话权控制实体的媒体流。若要求隐式话权控制，还须满足 §6.4：只有主叫 MCPTT ID 对应用户配置的 `allow-location-info-when-talking` 为 true，且 INVITE 尚未携带位置信息时，这一步才要求另附 `application/vnd.3gpp.mcptt-location-info+xml`，在 `location-info` 根元素下放 `Report`。

**另查：** [接听方式和转接](on-demand-private-originating-answer-mode-transfer.md)；[接受转发后如何填写](on-demand-private-originating-forwarding.md)；[私呼密钥如何产生](on-demand-private-originating-keying.md)；[先接先通配置项](../identity/mcptt-user-profile-first-to-answer-request.md)；[发话时上报位置的配置项](../identity/mcptt-user-profile-location-when-talking.md)。

只解释发起客户端的初始请求；不据此推断被叫已接受、已授予话权或已上报位置。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§11.1.1.2.1.1（发起客户端）。[结构化记录](on-demand-private-originating-invite.json)
