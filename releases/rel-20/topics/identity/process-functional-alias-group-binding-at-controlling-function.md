# 功能别名与组：控制功能何时拒绝整条 MESSAGE，何时创建或移除绑定？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9A.4.2.3.1–.2。在网 MCPTT 功能别名与组的绑定；本页只讲控制功能一端，不把用户配置档或参与功能那一跳的检查挪到这里。

## 看实际执行步骤，不只看 General 的角色名

确定本节由谁接收和处理 MESSAGE。

§9A.4.2.3 的标题是控制 MCPTT 功能，但其 General 写的是参与 MCPTT 功能接收来自 MCPTT 客户端的绑定／解绑请求。§9A.4.2.3.2 的标题含绑定／解绑，入口的请求名只写 binding，接着明确由控制 MCPTT 功能执行，步骤 6) 分别处理创建和移除。保留这些用词差异，不据此改写角色或缩掉解绑分支。（§9A.4.2.3.1、§9A.4.2.3.2；General 唯一项目；Receipt 标题、引导请求及执行主体、6)a)–b)）

## 资源不足可回 500，缺指定业务特征须回 403

控制功能收到本流程的 SIP MESSAGE。

若因资源不足而无法处理，或存在拥塞风险，控制功能可用 500 Server Internal Error 拒绝请求，可在该响应中带 RFC 3261 的 Retry-After，拒绝后不再执行余下步骤。若 Accept-Contact 头中没有带指定值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` 媒体特征标签，则须回 403 Forbidden 并停止。500 不是资源紧张时的必选响应。（§9A.4.2.3.2；步骤 1)（may reject；may include Retry-After）；2)（Accept-Contact，shall reject））

## 正文不足以确定别名或组：两项检查的 Warning 都是 177

控制功能检查 `application/resource-lists+xml` 正文，以及 `application/vnd.3gpp.mcptt-info+xml` 中的指示与别名元素。

步骤 3) 的缺项表述是“does not contain”资源列表正文“or” `<binding-ind>` “and” `<binding-fa-uri>`；步骤 4) 同样写法，末项换成 `<unbinding-fa-uri>`。在各自所写条件下都须回 403，并带 Warning 177，表示无法确定要创建／移除绑定信息的目标别名或组，随后停止。两步没有分别写“仅当指示为 true／false”；不能自行补成两个带方向前提的校验公式。（§9A.4.2.3.2；步骤 3)、4) 的正文、元素名、连接词、Warning 与停止条件）

## 列表里一个组已有同一用户的其他别名绑定，就拒绝这条请求

检查收到的资源列表正文中 `<resource-lists>` 的 `<list>` 里各 `<entry>` 的 `uri` 属性所给出的 MCPTT 组 ID。

只要其中任一组已有该 MCPTT 用户与其他功能别名的绑定，控制功能须拒绝整条 MESSAGE，回 403，按 §4.4 带 Warning 178，并跳过余下步骤。这里比较的是同一用户的其他别名，不是任意用户的绑定；条文也没让服务器跳过冲突组后继续处理列表中的其余组。（§9A.4.2.3.2；步骤 5)：any entry、other functional alias、same MCPTT user、拒绝及 Warning 178）

## true 创建绑定，false 移除绑定；两支都更新或存储客户端记录

前面的拒绝条件未终止流程；步骤 6) 的前提是 MCPTT 信息正文里 `<request-type>` 为 `fa-group-binding-req`。

若 `<binding-ind>` 为 `true`，须更新或存储 MCPTT 客户端记录，并为 `<binding-fa-uri>` 指定的别名与资源列表中的组创建绑定信息。若为 `false`，同样更新或存储客户端记录，把 `<unbinding-fa-uri>` 指定别名与所列组的绑定信息移除。解绑不是删除客户端记录，也不是停用该别名。（§9A.4.2.3.2；步骤 6) 的共同前提；6)a) 创建；6)b) 移除）

## 200 的 P-Asserted-Identity 填控制功能自己的公共服务标识

流程走到步骤 7)–8)，控制功能生成应答。

须按 TS 24.229 [4] 生成 200 OK，将 P-Asserted-Identity 头设为控制 MCPTT 功能的公共服务标识（PSI），并把 200 OK 发给 MCPTT 客户端。原文点名最终接收方，不指定中间跳数。这里要求填控制功能的 PSI，不是要求填发起用户的 MCPTT ID。（§9A.4.2.3.2；步骤 7)、7)a) 的应答与身份；8) 的接收方）

## 适用边界

客户端记录、功能别名与组的绑定信息是两件事。条文没有给数据库建模，也不能用第 8) 步的最终接收方推出响应在网络上直接到达客户端。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照 Stage 2：在哪一端保存绑定，取消组归属是否等于解绑？](functional-alias-group-binding-procedures.md)
- [对照 Stage 2：绑定／解绑请求与响应分别要表达哪些信息？](functional-alias-group-binding-information-flows.md)
- [查参与功能怎样发起转送并处理响应](route-functional-alias-group-binding-through-participating-mcptt-function.md)
