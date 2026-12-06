# 功能别名 PUBLISH 到达服务端：谁能改，200 OK 又确认了什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.3。这里看服务该 MCPTT 用户的服务器，从识别入站 PUBLISH 到发出 200 OK 后比较 PIDF 的 entity。先区分“请求由谁发起”“要改谁的状态”，再核对“这个用户可以改哪些别名”。

## 五项同时满足，才进入这条 PUBLISH 处理流程

服务器收到 SIP PUBLISH。

① Request-URI 含服务该用户的发起侧或终止侧参与 MCPTT 功能的公共服务标识（PSI）；② 有 `application/vnd.3gpp.mcptt-info+xml` 正文，其中 `<mcptt-request-uri>` 标明本服务器服务的 MCPTT ID；③ `P-Asserted-Service` 头含 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；④ `Event` 头的事件类型为 `presence`；⑤ 有按 §9A.3.1 表示逐用户功能别名信息的 `application/pidf+xml` 正文。请求行里的 PSI 指服务功能，第二项里的 ID 才指用户。（§9A.2.2.2.3；入口 1)–5)，在“then the MCPTT server”之前）

## 目标用户从正文取，发起人从哪里取要看 Request-URI

请求已进入上述流程，需要确定 served MCPTT ID 和 originating MCPTT ID。

被服务用户的 MCPTT ID 一律取自 MCPTT 信息正文的 `<mcptt-request-uri>`。若 Request-URI 含发起侧参与功能的 PSI，服务器须从 `P-Asserted-Identity` 头中的公共用户标识识别发起人的 MCPTT ID；若含终止侧参与功能的 PSI，则从同类信息正文的 `<mcptt-calling-user-id>` 识别。原文要求从公共用户标识识别发起方，但没有规定公共用户标识与 MCPTT ID 的字符串必定相同或不同。请求行里的 PSI 用于区分两条识别路径，不是用来直接认人。（§9A.2.2.2.3；服务器步骤 1)–3)：served ID 与两条 originating ID 取值路径）

## 身份不相同，或发起人无权改：403 并停止

服务器已识别发起人与被服务用户。

步骤 4) 的连接词是“或”：发起方 MCPTT ID 不同于被服务 MCPTT ID，或者发起方无权修改该被服务用户的功能别名状态，任一成立，服务器就须返回 SIP 403 (Forbidden)，不再继续。即使被授权，两个 ID 不同也会命中此条件；即使 ID 相同，也不能省略授权条件。该步没有指定下一项 4B) 的 Warning 文本。（§9A.2.2.2.3；服务器步骤 4) 的 or、403 和停止条件）

## 逐个核对别名资格：名单或类别其一即可；任何一项失败就拒绝请求

步骤 4) 未拒绝，服务器按每个随请求带来的功能别名检查被服务用户的资格。

步骤 4A) 有两种通过方式：该别名列在 MCPTT 用户配置档的 OnNetwork/anyExt/FunctionalAliasList 的任一 entry 中；或者配置档有 `<authorized-functional-alias-categories>`，且根据本地策略，其值表明该用户有权改这个别名。光有类别元素还不够。只要有一个随请求带来的别名未通过，4B) 要求返回 403 并停止，Warning 头中的警告文本为 `201 user not authorized to change the functional alias status`。这里的 201 是文本的一部分，不是 SIP 响应码。另用何种机制告诉用户哪些别名可被激活，不在本规范范围内。（§9A.2.2.2.3；服务器步骤 4A)a)–b)、4B)（Warning 内引 §4.4）；紧随其后的注）

## Expires 缺失与取零不同：缺失回 423，零有自己的分支

前述身份和逐别名权限检查已通过。

Expires 缺失，或值非零且小于 4294967295：服务器须返回 SIP 423 (Interval Too Brief)，响应中设 `Min-Expires: 4294967295`，并停止处理。通过这道检查后，非零值的候选有效期按 RFC 3903 确定；零值的候选有效期须设为零。因此 0 不触发此项 423，但这并不等于别名已经停用。（§9A.2.2.2.3；服务器步骤 5)–7)：423 的二选一条件、Min-Expires、两种候选有效期）

## 先发 200，再比对 PIDF entity：收到成功响应不等于变更已经落地

前面没有提前终止，服务器已得出候选有效期。

步骤 8) 要求按 TS 24.229、RFC 3903 回复 SIP 200 OK，响应的 Expires 设为候选有效期。接下来的步骤 9) 才比对 PIDF 正文 `<presence>` 的 `entity` 属性与被服务用户 MCPTT ID；不同就不再执行后续步骤。该处没有要求再发第二个错误响应。因此抓到 200 可以确认服务器在步骤 8) 作了回应，却不能单凭它断言 PIDF 身份一致或别名状态已变。（§9A.2.2.2.3；服务器步骤 8)、8)a) 和 9)，按原文顺序）

## 适用边界

只覆盖本条入口和服务器步骤 1)–9)。后续别名记录的查找、实际状态变更及通知不在本页；不能从 200 OK 推断别名已经激活、停用或接管。本条入口条件不齐时应走哪条错误响应，也不能用这些步骤倒推。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从客户端看：什么时候生成 PUBLISH，怎样区分激活、停用和接管？](publish-mcptt-functional-alias-status-change.md)
- [从服务端看：哪种角色负责什么记录？](mcptt-functional-alias-serving-server-roles-and-records.md)
- [查返回 200 并核对 entity 之后怎样更新候选列表](reconcile-mcptt-functional-alias-entries-after-publish.md)
- [对照入站订阅的 AND 判断与通知内容](serve-mcptt-user-functional-alias-subscription-and-notify.md)
