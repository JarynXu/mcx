# 伙伴组回了 403 或 200：控制功能何时改邀用户，何时等待话权请求？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.1.2。控制 MCPTT 功能（CF）已向伙伴系统中服务目标组的非控制 MCPTT 功能发出 INVITE。以下区分 INVITE 的两类响应，以及此后独立到达的话权请求 INFO。

## 403 要同时核对策略、告警码、名单头和正文

CF 收到对上述 INVITE 的 SIP 403 (Forbidden)，本地策略允许采用此分支；响应的 Warning 头含 MCPTT 告警码 128，并且同时含有 P-Refused-URI-List 头和 RFC 5318 所述的 application/resource-lists+xml 正文。

CF 须进入下述人数检查与逐用户邀请流程。注 5 说明，该正文列的是伙伴系统中待邀用户的 MCPTT ID，场景是用查询方式重组后邀请他们加入预安排组呼（TS 23.379 §10.6.2.4.2）。单凭 403 不触发此流程。（§10.1.1.4.1.2；403 分支引导句、条件 1)–2)、注 5）

## 比较的是组成员数；超限时由运营商策略决定从名单里选谁

上述 403 分支的条件齐备。CF 须检查 MCPTT 组的成员数是否超过组文档中的 `<on-network-max-participant-count>`（TS 24.481）。

若超过，只从 application/resource-lists+xml 正文中邀请该上限数量的成员；由运营商策略决定选谁。CF 须按本条使用 URI-List 的 MCPTT ID 清单邀请用户。比较对象不是收到的 URI 条目数，也没有规定取名单前几位。（§10.1.1.4.1.2；403 分支动作 1)、注 6、动作 2)）

## 200 一到就与媒体面交互；订阅会议事件另有条件

CF 收到伙伴侧针对上述 INVITE 的 SIP 200 (OK)。

CF 须按 TS 24.380 §6.3 与媒体面交互。若至少一名受邀 MCPTT 客户端已订阅会议事件包，CF 还须按 §10.1.3.4.3 向非控制 MCPTT 功能订阅该事件包。注 7 将 CF 回复呼叫发起客户端之前的流程指向 §10.1.1.4.2。（§10.1.1.4.1.2；INVITE 的 200 分支步骤 1)、注 7、步骤 2)）

## 200 指示话权已被占用时，等待伙伴发送请求

同一 INVITE 的 200 (OK) 含 `<floor-state>`，值为 `floor-taken`。

CF 须等待非控制 MCPTT 功能发送含话权请求的 SIP INFO。这一步看 200 中的话权状态，不以是否有客户端订阅会议事件为条件。（§10.1.1.4.1.2；INVITE 的 200 分支步骤 3)）

## INFO 同时匹配进行中的临时组会话及已受邀的组

CF 收到含话权请求的 SIP INFO：Request-URI 中的 MCPTT 会话 ID 标识一条进行中的临时组会话；同时，application/vnd.3gpp.mcptt-info+xml 正文的 `<mcptt-calling-group-id>` 指明一个已受邀加入该临时组会话的组的 MCPTT 组 ID。

CF 须按 TS 24.229 向非控制 MCPTT 功能回复该 INFO 的 SIP 200 (OK)，并按 TS 24.380 §6.3 与媒体面交互。Request-URI 选会话，正文匹配受邀的组，不是用用户 ID 来匹配。（§10.1.1.4.1.2；INFO 分支条件 1)–2)、动作 1)–2)）

## 适用边界

本条未规定从名单中选人的排序算法。对 INVITE 收到 200 和对 INFO 发出 200 是两件事；后者确认处理该 SIP 请求，不等于已授予话权。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [若是始发客户端收到 403，另查 Warning 120 和归属条件。](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)
- [回看始发参与功能如何把普通组与重组请求送往控制侧。](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [回看发给伙伴组的邀请字段](invite-partner-hosted-mcptt-group-at-controlling-function.md)
