# MCPTT 首应答私呼：谁有权提出请求？

查**准备提出请求的 MCPTT 用户**的配置档。TS 24.484 V20.1.0 §8.3.2.7 表 8.3.2.7-42 解释 `allow-request-first-to-answer-call`：`true` 表示该用户获准请求首应答呼叫，`false` 表示该用户未获这项许可。

例如，甲想发起首应答私呼，请乙和丙作为候选。甲的字段为 `true`，说明甲有权提出这个请求。它不说明乙或丙能否被邀请、谁已应答，或呼叫是否已建立。要查有接收用户应答后其他候选怎么办，看 [Stage 1 的首应答私呼要求](../calls/private-call-first-to-answer.md)。

**字段在哪？不写算什么？** §8.3.2.1 第 11(b)(xxxviii)(E) 项把它列在 `ruleset/rule/actions/anyExt` 内，是可选项。§8.3.2.3 将它声明为全局 `xs:boolean` 元素，没有 `default` 或 `fixed`。表 42 只有显式 `true` 和 `false` 两行。就这些条文而言，未写不等于写了 `false`，也不等于默认准许。

**要查谁处理请求、回什么消息？** 表 42 的两行都指向 TS 24.379 [9] 的程序，没有指定由哪个服务器功能裁决，也没给拒绝码。表前另将配置字段对应到 TS 24.483 [4] §5.2.48T 的 `AllowedRequestFirstToAnswerCall` 管理对象。两个引用一个指呼叫程序，一个指配置管理；这里未据它们核定实际处理结果。

依据：[3GPP TS 24.484 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，Release 20，Stage 3，§8.3.2.1、§8.3.2.3、§8.3.2.7 表 8.3.2.7-42 · [来源记录](../../sources.json) · [结构化记录](mcptt-user-profile-first-to-answer-request.json)
