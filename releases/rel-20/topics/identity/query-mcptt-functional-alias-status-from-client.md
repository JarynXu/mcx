# 查功能别名：从用户找别名，或从别名找激活者，SUBSCRIBE 分别怎么写？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.1.3。发送方是 MCPTT 客户端。先区分查询的方向，再区分这是初次查询，还是已有订阅内的操作。

## 两种查询的方向相反；SIP Request-URI 都标识始发参与功能

要查自己已激活或获准接管的别名、其他用户已激活的别名，或者反查激活某一别名的 MCPTT 用户 ID。

客户端须按 TS 24.229、RFC 3856 和 RFC 6665 生成初始 SIP SUBSCRIBE。Request-URI 填为该 MCPTT 用户服务的始发参与 MCPTT 功能的公共业务标识（PSI），不是直接把要查的用户或别名当作 SIP 收件地址。查询目标另写入信息体。（§9A.2.1.3；注 1、初始查询目的清单；初始 SUBSCRIBE 步骤 1)）

## 按用户查已激活的别名，和按别名查激活者：正文的键和值都不同

在初始 SUBSCRIBE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中表达查询。

按用户查已激活的别名：`<mcptt-request-uri>` 填目标用户的 MCPTT ID，`<request-type>` 填 `functional-alias-status-determination`。按别名查激活者：`<mcptt-request-uri>` 填功能别名，`<req-type>` 填 `fa-user-status-determination`。两个类型元素都在 `mcpttinfo/mcptt-Params/anyExt` 下；本版两项分别写作 `request-type` 与 `req-type`，不将它们改成同一个名字。（§9A.2.1.3；初始 SUBSCRIBE 步骤 2)a)–b) 与 2a)a)–b)）

## 过滤正文限定通知内容，业务标识在 P-Preferred-Service

客户端按本条构造初始 SUBSCRIBE。

须带 `application/simple-filter+xml` 正文，表示逐功能别名的 presence 通知内容限制。步骤 2b) 在这里引用 §9.3.2，保留该原文编号。P-Preferred-Service 头须携带 MCPTT ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；不能把它与信息体里的查询类型值混用。（§9A.2.1.3；初始 SUBSCRIBE 步骤 2b)、3)，业务标识内引 TS 24.229 和 RFC 6050）

## 同样是 Expires=0：在初始请求中只取当前状态，在对话内则取消订阅

先判断是初始 SUBSCRIBE，还是为续订或退订发起的对话内 SUBSCRIBE。

初始请求中，要当前状态及后续通知，Expires 设为 4294967295；只取当前状态，设为 0。续订或退订须在对话内发 SUBSCRIBE：要当前状态及后续通知仍设为 4294967295，退订设为 0。两种请求均要求 presence 事件和包含 `application/pidf+xml` 的 Accept；本条两处把事件头写作 `Events`。（§9A.2.1.3；初始 SUBSCRIBE 步骤 4)–7) 及注 2；对话内 SUBSCRIBE 引导段、步骤 1)–4) 及注 3）

## 从逐用户 NOTIFY 读取每个别名的状态；p-id-fa 用来关联 PUBLISH

收到规定的 SIP NOTIFY，且它带有按 §9A.3.1 构造的逐用户功能别名 `application/pidf+xml` 正文。

客户端须从正文判定该 MCPTT 用户的各个功能别名的状态。若正文根元素 `<presence>` 下有 `<p-id-fa>`，其值指出触发发送这条 NOTIFY 的 SIP PUBLISH 请求，不是订阅 ID。这里没有要求每条 NOTIFY 都携带该元素。（§9A.2.1.3；接收 NOTIFY 段，两句；内引 §9A.3.1）

## 检测到激活或停用，才触发这里所说的后续归属流程

MCPTT 客户端检测到功能别名激活或停用。

客户端须执行 §9.2.1.7 的流程。本句的条件是检测到这两种变化，不是收到任意一条 NOTIFY 就无条件入组或退组。（§9A.2.1.3；条末功能别名激活或停用条件；内引 §9.2.1.7）

## 适用边界

本页是状态查询，不是用 PUBLISH 请求激活或接管别名。查询目的包括按别名找激活者，但条末对 NOTIFY 的明确处理条件写的是逐用户功能别名正文；不能据它补写逐别名结果的解析步骤。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看 Stage 2 的按人查询：服务器怎样按目标用户返回已激活别名](active-functional-alias-user-query-procedure.md)
- [看 Stage 2 的反向查询：给定别名，怎样查激活者](active-functional-alias-usage-query-procedure.md)
- [看检测到别名变化后的归属规则：哪些动作须执行，哪些只是允许](../groups/mcptt-client-rules-for-group-affiliation.md)
- [查三种客户端流程怎样衔接](find-mcptt-functional-alias-procedures-and-order-client-status-check.md)
- [查触发别名状态变化的 PUBLISH](publish-mcptt-functional-alias-status-change.md)
