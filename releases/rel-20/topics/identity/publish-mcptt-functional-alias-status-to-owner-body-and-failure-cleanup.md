# 向别名所属服务器发 PUBLISH：正文列谁，失败时删哪条记录？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.6 步骤 8–10 及其后续处理。发送方是为 MCPTT 用户服务的服务器，对端是拥有功能别名的服务器。先认准本次用户和别名，再分别判断改哪条记录、正文写谁、失败后删什么。

## 只给四项条件同时成立的待激活记录写入本次 p-id-fa

已为本次发布生成全局唯一的 current p-id-fa，需要把本地待激活记录与本次发布关联。

先在 §9A.2.2.2.2 的用户条目列表中，以本次受服务的 MCPTT ID 找到用户条目。只看该条目下的别名记录：状态为 activating、别名 ID 等于本次处理的 ID、尚未到期、activating p-id-fa 尚未设置。对每条满足条件的记录，把 activating p-id-fa 设为 current p-id-fa；已有值不覆盖。（§9A.2.2.2.6；步骤 8)a)–b)、9)a)–b) 及赋值；current p-id-fa 见步骤 7)）

## PIDF 按别名列用户；选用户的条件和写关联值的条件不同

发送方构造 application/pidf+xml 正文，表达本次处理的功能别名的状态。

须按 §9A.3.1.2 构造按别名的状态信息，并列出所有满足条件的受服务 MCPTT 用户 ID：别名记录匹配本次别名、未到期，状态为 activating（带或不带 take-over 元素均可）或 activated。该别名记录必须在相应用户条目的别名列表中，而且这个用户条目须是受服务用户条目（步骤 10)c)）。这里不要求 activating p-id-fa 为空。列出符合条件的 ID，不等于把同一服务器所服务多人的状态变更合成一个 PUBLISH；注 1 明说本版不支持后者。（§9A.2.2.2.6；步骤 10) 首句及 a)–c)；注 1；正文构造指向 §9A.3.1.2）

## p-id-fa 写在 presence 下；functionalAlias 不带 expires

已选好要写入这份按别名组织的 PIDF 正文的用户 ID。

须把 presence 根元素的 p-id-fa 子元素设为 current p-id-fa；不得在 functionalAlias 元素上加 expires 属性。这是 XML 属性的限制，不是取消 SIP Expires 头。注 8 说明，functionalAlias 的 status 属性表示本请求是否要求接管，不表示接管已经成功。随后，服务器须按 TS 24.229 发送 SIP PUBLISH。（§9A.2.2.2.6；步骤 10)c) 后的两项元素约束、注 8、发送段；SIP Expires 头见步骤 4)、5)）

## 超时或收到指定响应，只删本次用户条目下匹配该别名的记录

满足任一条件：① 为本次受服务用户激活或停用该别名而发送的 SIP PUBLISH，其 Timer F 到期。② 收到对本流程所发 SIP PUBLISH 的 3xx、4xx、5xx 或 6xx 响应。第二项不受第一项的激活或停用条件限制。

发送方须删除该受服务用户条目的别名列表中，别名 ID 等于本次处理 ID 的每一条记录。删除条件没有再要求状态为 activating、尚未到期或 activating p-id-fa 匹配。不能据此清理其他用户名下的同名别名、删除整条用户记录，或推断别名所属端也执行了删除。（§9A.2.2.2.6；发送段之后的 Timer F 分支及独立的 SIP 响应分支；删除步骤 1)a)–b)）

## 适用边界

这里是服务器间 PUBLISH 的正文与发送方清理，不是客户端 PUBLISH。列出的用户 ID 是别名状态信息，不代表一份请求可以合报多人的状态变更。这个片段没有给出成功响应后的处理、重试策略或别名所属侧的最终状态。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [定位这次改动的记录：服务侧用户条目和别名条目怎样分层？](mcptt-functional-alias-serving-server-roles-and-records.md)
- [对照另一跳：客户端发给用户服务侧的 PUBLISH 如何表达激活、接管或停用？](publish-mcptt-functional-alias-status-change.md)
- [如果目的是反查谁激活了某个别名，看客户端的状态查询，不是本次服务器间发布](query-mcptt-functional-alias-status-from-client.md)
- [回看对外 PUBLISH 的地址、头和信息体](route-functional-alias-publish-from-serving-mcptt-server.md)
