# 服务端收到组归属 PUBLISH：什么时候回 200，什么时候才改组状态？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.3。为 MCPTT 用户服务的服务器处理客户端的组归属 PUBLISH。先核来信和身份，再决定发布有效期；成功响应并不等于所有组已归属。

## 入口：路由、服务标记、事件和两个消息体必须同时匹配

收到 SIP PUBLISH，Request-URI 是服务该用户的发起侧或终接侧参与 MCPTT 功能的公共服务身份（PSI）。

MCPTT 信息体（application/vnd.3gpp.mcptt-info+xml）的 `<mcptt-request-uri>` 须标识本服务器服务的 MCPTT ID；P-Asserted-Service 须携带 MCPTT ICSI（urn:urn-7:3gpp-service.ims.icsi.mcptt），Event 须为 presence，且要有按 §9.3.1 表示逐用户归属信息的 application/pidf+xml 正文。这些是进入本条后续步骤的共同条件，不是缺任一项即按本条回 403。（§9.2.2.2.3；收到 SIP PUBLISH 的入口条件 1)–5)）

## 目标用户看信息体；发起用户的取法随路由而变

请求满足入口条件。服务器以 MCPTT 信息体 `<mcptt-request-uri>` 中的 ID 确定被服务的用户。

若寻址到发起侧参与功能，从 P-Asserted-Identity 头的公共用户身份确定发起 MCPTT ID；若寻址到终接侧参与功能，从 MCPTT 信息体的 `<mcptt-calling-user-id>` 取发起 ID。发起 ID 不同于被服务 ID，且没有修改后者归属状态的授权时，必须回 403 Forbidden 并停止。两个 ID 不同本身不是拒绝理由。（§9.2.2.2.3；步骤 1)–4)）

## 先定发布有效期并回 200，再核 PIDF 的 entity

已通过上述身份检查。

Expires 缺失，或给了非零且小于 4294967295 的值，必须回 423 Interval Too Brief，Min-Expires 填 4294967295，然后停止。否则，非零时按 RFC 3903 确定候选有效间隔，零值则取零。服务器回 200 OK，在 Expires 中给出候选有效时间。此后才比较 PIDF 的 `<presence>` 的 entity 属性与被服务 MCPTT ID：不一致就停止剩余步骤。200 不证明组列表已改。（§9.2.2.2.3；步骤 5)–9)）

## 按用户和客户端定位，保留修改前的组列表

PIDF 的 entity 与被服务 MCPTT ID 相符。

从 `<presence>` 下 `<tuple>` 的 id 属性取得被服务客户端 ID。先按被服务 MCPTT ID 找用户条目，再在该条目中按客户端 ID 找客户端条目。复制该客户端的组条目列表，作为下文与候选列表比对的原列表。（§9.2.2.2.3；步骤 10)–13)）

## 非零间隔且本次列出了某组：续用旧条目，或新建为 affiliating

候选间隔非零，PIDF 中 `<presence>/<tuple>/<status>/<affiliation>` 的 group 属性列出该组。

原条目尚未到期：复制到候选列表，到期时间改为当前时间加候选间隔；旧状态若为 deaffiliating 或 deaffiliated，还须改为 affiliating，并以本次 `<presence>` 下的 `<p-id>` 更新 affiliating p-id。原条目不存在或已到期：新建候选条目，状态设为 affiliating，用同样的到期时间和本次 p-id。这里没有把新归属直接记作 affiliated。（§9.2.2.2.3；步骤 14)a)i)A)–C)、14)a)iii)A)–D)）

## 非零间隔但本次没列出某个仍有效的旧组：保留条目，并按旧状态处理

候选间隔非零，旧组条目未到期，本次 PIDF 的各个 affiliation 的 group 属性均未列出该组。

复制旧条目。旧状态为 affiliated 或 affiliating 时，新条目改为 de-affiliating，到期时间设为当前时间加两倍 timer F。此分支不要求把每个未列出的旧条目一律删除，也没有给其他旧状态强加这两项更新。（§9.2.2.2.3；步骤 14)a)ii)A)、B)）

## N2 按同一用户的不同组 ID 去重，不是按本机的条目数限额

在非零候选间隔分支，需要核对该用户的归属上限。

合并两处的组 ID：本客户端候选列表，以及同一被服务用户下其他客户端各自的组列表。只算未到期、且状态为 affiliating 或 affiliated 的组，按 ID 去重。若数量大于该用户配置档 Common 下 MaxAffiliationsN2 的 N2 值，须按服务提供方策略把候选组 ID 减到恰好 N2 个。注举例按 PUBLISH 中的顺序、组的重要性或优先级取舍；未规定一律采用哪种排序。（§9.2.2.2.3；步骤 14)b)i)–ii)、14)c) 及紧随其后的 NOTE）

## 零间隔时处理整个原列表，不沿用非零分支的筛选条件

候选有效间隔为零。

将原列表中每个组条目复制进候选列表，状态设为 de-affiliating，到期时间设为当前时间加两倍 timer F。该步骤不要求旧条目尚未过期，也不是收到 Expires: 0 就立即清空列表。（§9.2.2.2.3；步骤 15)a)i)–iii)）

## 替换后逐组比对：只有指定的新旧组合才走向组所属服务器的变更流程

候选组列表已按零或非零的相应分支构造完毕。

服务器必须用候选组列表替换被服务客户端条目中存储的组列表，再与步骤 13) 复制的原列表比对。下列组按 §9.2.2.2.6 处理：（1）原先无条目，现为 affiliating；（2）旧条目已过期，现为 affiliating；（3）旧条目未到期，原为 deaffiliating 或 deaffiliated，现为 affiliating；（4）旧条目未到期，原为 affiliated，现为 de-affiliating。第四项未列原为 affiliating 的情形，不照抄前面构造列表的条件。最后，从收到的 PIDF 的 `<presence>` 下的 `<p-id>` 取本次处理的 p-id，并为被服务用户执行 §9.2.2.2.5。此处要求进入后续流程，并未宣布远端归属成功。（§9.2.2.2.3；步骤 13)、16)、17)a)–d)、18)–19)）

## 适用边界

本条接收流程的入口明确列有逐用户 PIDF 体；客户端 §9.2.1.2 注 2 则说，目标用户在该客户端已无任何感兴趣的组时，Expires 置零即可，不要求 PIDF。本页不据此补写无 PIDF 请求的服务端处理，也不把组所属服务器的后续结果算作本条的结果。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查客户端如何表达全部组兴趣，以及 Expires 为零时 PIDF 的客户端说明](mcptt-client-publish-group-affiliation-change.md)
- [查客户端怎样通过 NOTIFY 判定实际归属状态](mcptt-client-determines-user-group-affiliation.md)
- [查服务端怎样按用户、客户端和组保存归属信息](serving-mcptt-server-affiliation-roles-and-stored-state.md)
- [查用户服务端如何报告组归属变更](serving-server-notifies-per-user-mcptt-group-affiliation.md)
