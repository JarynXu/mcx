# MCPTT 会议状态双向订阅：控制侧和非控制侧何时发 SUBSCRIBE？

临时组会话采用非控制功能连接方式时，控制 MCPTT 功能（CF）和非控制 MCPTT 功能（NCF）有两套方向相反的订阅过程。**发起条件和请求地址按方向看。** CF 查是否出现两个触发之一，再逐个筛选 NCF；NCF 在本文所核的入口看客户端的第一份会议状态订阅。[TS 24.379 V19.4.0 §10.1.3.1，印刷页 357](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=358)。

## 谁先发，取决于哪件事先发生

CF 按 §10.1.3.4.3 从两种事件进入：

- 收到某个 NCF 对其专用 INVITE 的 `200 OK`，而且 CF 处**已有至少一名参与者订阅** `conference`。
- 收到按 §10.1.3.4.1 处理的**首个参与者 SUBSCRIBE**，而且该组会话至少一个参与者是 NCF。

任一事件成立后，还要**逐个**检查目标 NCF：已从该目标收到它的专用 INVITE 的 `200 OK`，并且尚未向它发出这项 SUBSCRIBE，才为该目标开新 SIP 对话发送。例如首次订阅到了，NCF A 的专用 INVITE 已回 200，NCF B 还没回，CF 此时只选 A（且此前没向 A 发过）。已经发过、尚未收到订阅应答的目标，不因缺少应答就重新满足这个发送条件。[§10.1.3.4.1 第 5 项，印刷页 359](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=360)；[§10.1.3.4.3 开头及步骤 1–9，印刷页 360](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=361)。该节还明确 NCF 算临时组会话的参与者。[§10.1.3.4.3 末尾注，印刷页 361](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=362)。

NCF 在 §10.1.3.5.3 本身的入口，是收到 **MCPTT 客户端的首个** `conference` 订阅。§10.1.3.5.1 第 5 项也在入站处理步骤中按这个条件调用发送过程。CF 发来的订阅本身不算客户端首订。另一处调用该过程的入口见[已有预安排组呼收到 ACK 后的切换](../calls/ongoing-group-controller-invite.md)，不要把那里“已有客户端订阅”的条件改成首次订阅。[§10.1.3.5.1 第 5 项与 §10.1.3.5.3 开头，印刷页 362](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=363)；[§10.1.1.5.2.3 收到 ACK 后第 3 项，仅作对照，印刷页 314](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=315)。

## 同是 SUBSCRIBE，两侧的地址和组 ID 不互抄

| 看哪一处 | **CF → NCF** | **NCF → CF** |
| --- | --- | --- |
| 请求行的 `Request-URI` | 为伙伴系统拥有的组提供服务的 **NCF 的公共服务身份（PSI）** | **临时 MCPTT 会话身份**：此前专用 INVITE **请求**的 `Contact` 中收到的 SIP URI |
| `P-Asserted-Identity` | CF 的 PSI | §10.1.3.5.3 未另外列出这个头域的赋值 |
| MCPTT ICSI 所在服务头域 | `P-Preferred-Service` | `P-Asserted-Service` |
| `Accept-Contact` | `g.3gpp.mcptt`，带 `require` 与 `explicit` | `g.3gpp.icsi-ref`，值为 MCPTT ICSI，同样带 `require` 与 `explicit` |
| XML `mcptt-request-uri` | 组成 MCPTT 组 ID | 临时 MCPTT 组 ID |
| XML `mcptt-calling-group-id` | 临时 MCPTT 组 ID | 组成 MCPTT 组 ID |

两边的出站请求都用新 SIP 对话；均用 `Accept: application/conference-info+xml`，正文类型为 `application/vnd.3gpp.mcptt-info+xml`。MCPTT ICSI 为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；两边都写 `Expires: 4294967295`，这是**请求值**，不代表实际获准的时长。NCF 面向客户端使用自己生成的会话身份，详见[非控制功能的两种会话身份](noncontrolling-call-entry.md)。[§10.1.3.4.3 步骤 1–9，印刷页 360](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=361)；[§10.1.3.5.3 步骤 1–7(a) 及注，印刷页 362](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=363)；[§10.1.3.5.3 步骤 7(b)–8，印刷页 363](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=364)。

## 发端写的字段，与对端收件入口的字段同名吗？

不同。两条发端规则都写 `mcptt-calling-group-id`；两条收件入口都检查 `mcptt-calling-user-id`。CF 收件入口列的是参与者 MCPTT ID，或临时组会话中某 NCF 的组成 MCPTT 组 ID；NCF 收件入口列的是会话参与者或临时组 ID。两处收件入口另都写 `P-Asserted-Service`；上表仍按发送条款保留 CF 的 `P-Preferred-Service`。这是几处条文的字面对照，不能据此认定字段互为别名、途中会改写、对端会拒绝或放行。[§10.1.3.4.1 收件入口，印刷页 359](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=360)；[§10.1.3.5.1 收件入口，印刷页 361](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=362)。

发出订阅不证明已收到应答或取得会议状态。 实际收到后，查[会议状态怎样保存和转发](conference-peer-notify-forwarding.md)。普通客户端的订阅与权限见[会议状态订阅](conference-state.md)；专用 INVITE 的 200 与 INFO 分流见[伙伴侧的两个消息入口](../calls/partner-group-invite-ok-and-floor-info.md)；退订见[两侧的到期与终止](conference-subscription-termination.md)。
