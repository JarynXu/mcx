# MCPTT 临时组告警：符合条件的用户变了，PF 怎样通知 CF？

同一套条件，甲刚符合，乙刚不符合。**参与 MCPTT 功能（PF）一旦判定有这种变化，就须通知控制 MCPTT 功能（CF）；不必等客户端重发条件。** Rel-19 的告警条款在这里借用了临时组呼的两段程序：PF 按 [§12.1A.2.6](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=563) 转到 §17.3.5.2.1，CF 按 [§12.1A.3.6](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=568) 转到 §17.4.5.2.1。这个触发点是符合情况发生变化，不要求条件从未改过。

## PF 发的是哪些人的变化，不是一套新条件

PF 按 TS 24.229 和 RFC 3428 生成 SIP MESSAGE。三个身份不能互换：

| 位置 | 写什么 |
| --- | --- |
| SIP 请求行 `Request-URI` | CF 的公共服务身份（PSI）：请求发给谁。 |
| SIP 头 `P-Asserted-Identity` | PF 的 PSI：哪一个功能发出请求。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文的 `mcpttinfo/mcptt-Params/mcptt-request-uri` | PF 已保存的临时组身份：变的是哪个组。 |

`application/resource-lists+xml` 按 RFC 5366 列本次待增或待减用户的 MCPTT ID。若适用且符合本地策略，还带用于确定相应用户的功能别名。信息正文 `mcptt-Params/anyExt/req-type` 的取值跟着名单走：新增用 `adhoc-group-call-add-participants-request`，移除用 `adhoc-group-call-remove-participants-request`。虽然上层是**告警**，这里引用的两个名字仍写 **call**。跨信任域时，上表的目的 PSI 可标识伙伴系统的入口网关；它不保证请求直达最终 CF（§17.3.5.2.1 注 1–5）。

PF **先更新所存用户名单，再发送 MESSAGE**；收到 SIP 2xx 后按 TS 24.229 处理。本地名单变了，不是远端也变了的证据。依据：[§17.3.5.2.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=666)（印刷页 665–666）。

## 收到 200，可以确认到哪一步？

CF 对收到的增员或减员通知按以下顺序处理：

1. 没有 `application/resource-lists+xml` 正文：回 **403，Warning 187**，停止处理。这项检查写的是缺正文，不是正文存在但名单为空。
2. 按正文 `mcptt-request-uri` 查找有进行中会话的临时组。无法确定对应组：回 **403，Warning 195**，停止处理。有临时组告警本身，不证明能查到这样的组；这里也不要求为告警新建组呼。
3. 通过两项检查：CF 须对这条 MESSAGE **生成并发出 200**。接下来才是两个成员处理分支。

这里有一处会影响互通的字段差异。[§6.3.1.3 消息分类](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=102)和 PF 的构造条款都写 **`req-type`**，CF 的[§17.4.5.2.1 第 4、5 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=679)却检查 **`resp-type`**。两边的增减字符串一样，元素名不一样。仅凭 PF 发了规定的 `req-type` 并收到 200，不能断定 CF 走过增员或减员分支，也没有依据要求同时发两个字段。

## 哪些人才能被邀请或移出？

仅在 CF 分支实际匹配相应 `resp-type` 和名单时：

- **增员：**尚未邀请，并且“未被手动移除 **或** 未自行离开”的用户才列作待邀。原文写的是 **或**。CF 将待邀者纳入组；若会话仍在进行，按 §17.4.2.1.1 邀请。已邀请成员视为隐式归属，不等于已接听。
- **减员：**不再符合条件的用户中，未被手动邀请的才列作待移除。CF 把待移除者从组中移除；若会话仍在进行，按 §17.4.3.1.2 移出会话。

这些是被引用条款写的**会话**动作。给终端发**告警**是另一件事：[§12.1A.3.3](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=567) 另列 CF 获知客户端符合情况变化时的告警通知（新符合者的 `adhoc-alert-ind=true`，不再符合者为 `false`）。不能用 PF 收到的 200 证明终端已收到这些通知。

如果是**用户要改条件本身**，查[PF 转发修改请求和结果](adhoc-group-alert-participant-criteria-pf.md)（§12.1A.2.7/.8）及 [CF 处理修改请求](adhoc-group-alert-participant-criteria-cf.md)（§12.1A.3.7）。普通临时组呼如何从条件确定名单、何时停止，见[组呼名单的生命周期](../groups/adhoc-criteria-membership-lifecycle.md)；该页初建组呼的前提不是本告警入口的前提。

依据：3GPP TS 24.379 V19.4.0，印刷页 101、562、566–568、665–666、678–679。[结构化条件](adhoc-group-alert-pf-membership-change.json)。
