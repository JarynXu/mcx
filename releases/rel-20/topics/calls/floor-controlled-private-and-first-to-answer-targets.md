# 在网带话权时，私呼和先接先通呼叫分别要向几个人发起？

**私呼须向一名 MCPTT 用户发起；先接先通呼叫（first-to-answer）须向一份至少包含两名 MCPTT 用户的名单发起。** 两条要求的执行者都是发起呼叫的 MCPTT 客户端。

比如，B 同时登录两台终端，B 仍只算一名用户；名单列 B 和 C，才有两名候选用户。这是**发起时的目标数**，不是已接通人数，也不能据此推断发起端会发几条 SIP 消息。要查有人应答后其他候选人怎么办，看 [Stage 1 的先接先通业务要求](private-call-first-to-answer.md)；要查主叫是否有权提出请求，看[用户配置里的先接先通请求权限](../identity/mcptt-user-profile-first-to-answer-request.md)。

这两条人数要求位于 §11.1.1 的总则。这组过程同时覆盖按需会话和预建立会话，涉及 MCPTT 客户端、参与 MCPTT 功能和控制 MCPTT 功能。紧急私呼的发起、升级和取消也归在这里，不是普通私呼必须依次经过的三个步骤。无话权或离网私呼应从[第 11 章的分支](private-call-network-and-floor-procedure-scope.md)另查。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.1。
