# 服务用户的 MCPTT 服务器向别名所属方发 PUBLISH：发给谁，替谁改哪个别名？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.6。发送方是服务该用户的 MCPTT 服务器；本页覆盖发往功能别名所属方的 PUBLISH 的触发条件、请求地址、信息体和步骤 1)–7) 的字段。

## 四种发送目的；不能把多名用户的变更合发

服务用户的 MCPTT 服务器要针对一个所服务的 MCPTT ID 和一个所处理的功能别名 ID 发请求。

发送目的有四种：请求激活、请求停用、因接管而请求接管，或因先前发布的信息临近到期而再次请求激活。服务器须按 TS 24.229、RFC 3903 和 RFC 3856 生成 SIP PUBLISH。本版不支持用同一个 PUBLISH 承载该服务器所服务的多名 MCPTT 用户的别名状态变更。这是按用户划定的限制，不是客户端侧的别名数量规则。（§9A.2.2.2.6；注 1；引导段四项发送目的和生成 PUBLISH 的主句）

## Request-URI 指向谁，与沿途经过哪台网关是两件事

服务器为所处理的功能别名选择 PUBLISH 的请求地址。

Request-URI 须填与该别名 ID 关联的控制 MCPTT 功能的公共服务标识（PSI）。控制功能可在主系统，也可在伙伴系统。若控制功能位于不同信任域的伙伴系统，该 PSI 可以标识伙伴系统的入口网关；在同一条件下，主系统也可以经自己的出口网关路由此请求。前者说地址能标识谁，后者说请求可以怎么走，并非必须同时经过两个网关。服务侧如何确定控制功能或伙伴网关的 PSI、主系统如何经出口网关路由请求，本文档不规定。（§9A.2.2.2.6；1)；注 2–6）

## 请求行是服务地址；正文分别写别名和用户

服务器填写这条 PUBLISH 的 MCPTT 信息体。

须带 `application/vnd.3gpp.mcptt-info+xml` 正文。其中 `<mcptt-request-uri>` 填所处理的功能别名 ID，`<mcptt-calling-user-id>` 填所服务的 MCPTT ID。换句话说，SIP Request-URI 回答“发给哪个服务”，两个正文字段回答“改哪个别名、替哪个用户改”。（§9A.2.2.2.6；1)、2)a)–b)）

## 两个断言头分别标明 MCPTT 服务和发送服务器

服务器设置 PUBLISH 的服务标识和发送方身份。

P-Asserted-Service 须含 MCPTT 的 ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 TS 24.229 编码，头字段按 RFC 6050 使用。P-Asserted-Identity 须按 TS 24.229 填发送方 MCPTT 服务器的公共服务标识，而不是用户 ID 或功能别名 ID。（§9A.2.2.2.6；3)、6)）

## Expires 按激活或停用取值；当前 p-id-fa 须全局唯一

服务器设置本次发布的有效期和标识。

发激活请求时，Expires 须设为 4294967295，即 RFC 3261 为此头字段定义的最大值。发停用请求时，Expires 须设为 0。步骤 4)–5) 没有单列接管的有效期。步骤 7) 另要求服务器把当前 p-id-fa 设为全局唯一值；p-id-fa 不是 Expires，也不是所处理的功能别名 ID。（§9A.2.2.2.6；4)–5)、注 7、7)）

## 适用边界

这是服务器发往别名所属方的请求，不是客户端发给服务侧的 PUBLISH。本页到步骤 7) 为止，不含后续用户信息条目、PIDF 正文构造和响应处理。构造请求不等于别名变更成功。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照客户端发往服务侧的 PUBLISH（§9A.2.1.2）：Request-URI 是发起侧参与功能的 PSI，正文 `<mcptt-request-uri>` 是用户的 MCPTT ID，服务头是 P-Preferred-Service。](publish-mcptt-functional-alias-status-change.md)
- [看服务用户的服务器负责什么、保存哪些功能别名记录。](mcptt-functional-alias-serving-server-roles-and-records.md)
- [回看哪些候选状态变化触发向所属端发布](reconcile-mcptt-functional-alias-entries-after-publish.md)
- [查对外 PUBLISH 的 PIDF 内容、请求关联与超时处理](publish-mcptt-functional-alias-status-to-owner-body-and-failure-cleanup.md)
