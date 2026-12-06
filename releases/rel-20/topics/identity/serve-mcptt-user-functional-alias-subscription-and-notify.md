# 订阅一个用户的功能别名：服务器何时回 403，NOTIFY 会列出哪些别名？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9A.2.2.2.4、9A.2.2.2.5。这里是为目标用户服务的 MCPTT 服务器；查询方向是给定用户查其别名，不是给定别名反查激活者。

## 先识别按用户查别名的 SUBSCRIBE：请求地址和正文里的目标并非同一标识

服务器收到 SIP SUBSCRIBE，判断是否进入 §9A.2.2.2.4。

须同时满足四项：① Request-URI 含为该用户服务的始发或终接参与 MCPTT 功能的公共业务标识（PSI）；② `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-request-uri>` 标识本服务器服务的 MCPTT ID，且 `mcpttinfo/mcptt-Params/anyExt/request-type` 为 `functional-alias-status-determination`；③ P-Asserted-Service 中有 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；④ Event 中有 `presence`。不是只要事件名匹配就进入本流程。（§9A.2.2.2.4；接收 SUBSCRIBE 的条件 1)–4)，含 2)a)–b)；条件 3) 内引 TS 24.229、RFC 6050）

## 目标读正文；识别请求发起者要看请求到了哪个参与功能

请求满足上述条件，服务器须识别 served MCPTT ID 和 originating MCPTT ID。

目标一律取 MCPTT 信息体的 `<mcptt-request-uri>`。若 Request-URI 是始发参与功能的 PSI，服务器从 P-Asserted-Identity 的公共用户标识识别发起者；若是终接参与功能的 PSI，就从同一信息体的 `<mcptt-calling-user-id>` 识别发起者。（§9A.2.2.2.4；MCPTT server 步骤 1)、2)、3)）

## 订阅的 403 条件是“不同人 且 无修改权”，不是“或”

已识别发起者和所查用户，执行本订阅流程的拒绝判断。

仅就本步骤，若发起者 ID 不同于目标 ID，且发起者未获准修改目标的功能别名状态，服务器须发 SIP 403 Forbidden，并停止后续步骤。只查他人，不足以触发这一条；原文查的是“修改”权限，不是另设的“查看”权限。相邻的 PUBLISH 状态修改流程 §9A.2.2.2.3 步骤 4) 写的是 OR，不能把那里的判断搬来处理 SUBSCRIBE。（§9A.2.2.2.4；MCPTT server 步骤 4)（and）；对照 §9A.2.2.2.3 的 PUBLISH 步骤 4)（or））

## 200 OK 应答的是 SUBSCRIBE；订阅有效期间还要通知变化

服务器按 §9A.2.2.2.4 处理请求，未在步骤 4) 拒绝并停止。

服务器须按 TS 24.229、RFC 6665 为该 SUBSCRIBE 生成 SIP 200 OK。订阅存续期间，所服务 MCPTT ID 的信息变化时，服务器须按 §9A.2.2.2.5 通知订阅者。不要把答复 SUBSCRIBE 和发送承载别名状态的 NOTIFY 当成同一条消息。（§9A.2.2.2.4、§9A.2.2.2.5；§9A.2.2.2.4 步骤 5) 及条末订阅存续期；§9A.2.2.2.5 引导段、步骤 3)）

## 按目标 MCPTT ID 选用户记录；过期和已停用是两个独立的排除条件

服务器为目标用户的功能别名变化生成通知正文。

先从 §9A.2.2.2.2 的 MCPTT 用户信息条目列表中选出 MCPTT ID 等于目标 ID 的条目，再按 §9A.3.1 生成逐用户的 `application/pidf+xml`。别名条目有效期已过，不得纳入其信息；状态为 `deactivated` 也不得纳入，即使有效期尚未到。这并没有把所有非 `activated` 状态都列为排除项。步骤 1) 定义的是匹配的单个用户条目，步骤 2) 英文改称 “served list of the MCPTT user information entries”；不能据此跨用户取数。（§9A.2.2.2.5；步骤 1)a)–b) 及其结句；步骤 2) 引导段及 a)、b)）

## NOTIFY 属于这份订阅；p-id-fa 标的是触发它的 PUBLISH

服务器按 §9A.2.2.2.5 向该订阅者发送逐用户的别名信息。

若调用来自 §9A.2.2.2.3，且该流程已识别本次处理的 p-id-fa 值，服务器须将该值写入 NOTIFY 的 PIDF 正文根元素 `<presence>` 的子元素 `<p-id-fa>`。这是关联触发变更的 PUBLISH 的条件，不是订阅 ID，也不能推成所有 NOTIFY 的必填项。服务器按 TS 24.229、RFC 6665 为 §9A.2.2.2.4 创建的订阅发送 SIP NOTIFY，并须附前一步生成的逐用户 PIDF 正文。（§9A.2.2.2.5；步骤 2)c)、3)；2)c) 内引 §9A.2.2.2.3 的 handled p-id-fa）

## 适用边界

这两条规定订阅应答和逐用户状态通知，不改变别名状态。本页说的 403 是该步骤规定的拒绝条件，不是所有 SIP 错误的清单；200 OK 不代表某个别名已激活。正文不收录某条记录，也不等于服务器删除了记录。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从客户端看：怎样构造 SUBSCRIBE、怎样理解 NOTIFY 中的 p-id-fa](query-mcptt-functional-alias-status-from-client.md)
- [从服务器看：MCPTT 用户记录里用哪种标识查找别名条目](mcptt-functional-alias-serving-server-roles-and-records.md)
- [区分状态变更：客户端怎样用 PUBLISH 请求激活、接管或停用](publish-mcptt-functional-alias-status-change.md)
- [对照入站 PUBLISH 的 OR 判断与早期响应](check-functional-alias-publish-at-serving-mcptt-server.md)
- [查入站发布怎样改变服务端列表](reconcile-mcptt-functional-alias-entries-after-publish.md)
