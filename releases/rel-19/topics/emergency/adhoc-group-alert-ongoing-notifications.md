# MCPTT 临时组告警：谁收到变化通知，谁能看名单？

**控制 MCPTT 功能（CF）获知甲刚符合条件、乙不再符合，就分别发通知给甲和乙。** 名单是另一条 SIP MESSAGE，发给获准接收名单的人。甲收到告警，不代表甲有权限看名单。

## 告警发给符合情况发生变化的人

| CF 获知什么 | 给这个用户发什么 |
| --- | --- |
| 新符合条件 | SIP MESSAGE，`adhoc-alert-ind=true`。 |
| 原来符合，现在不符合 | SIP MESSAGE，`adhoc-alert-ind=false`。给乙发 `false` 不等于撤销整组告警。 |

[§12.1A.3.3 第 1–2 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=567)对每个变化用户调用 [§6.3.3.1.11](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=136)，并依 [§6.3.3.1.23](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=145) 补充正文。后者第 1 项写 `true`，不再符合分支的第 2(b) 项明确把这条通知设为 `false`。两支都必须有 `application/vnd.3gpp.mcptt-info+xml` 正文并按 TS 24.229 发送。正文的 `mcptt-calling-user-id` 是**当前告警发起者**的 MCPTT ID，不是收件人；组织字段 `mc-org` 取用户档的 `MissionCriticalOrganization`。§6.3.3.1.11 的概述说的是已归属但未参加的成员；§12.1A.3.3 明列本次变化的用户，不是向全组广播。

**条件字段必须带；值的回指有缺口。** 两支都在 `mcpttinfo/mcptt-Params/anyExt` 带 `call-participants-criterias`，写的是按 §12.1A.3.4 第 5(b) 项所得值。[§12.1A.3.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=568) 本身没有分步，只指向 §17.4.6.1。[§17.4.6.1 第 5(b)(i) 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=681)写的是发给 PF 的查询中取入站 **SIP INVITE** 值，或按本地策略修改。本条不能据此改写成“照抄本次 MESSAGE 的条件”，也没要求先有一条 INVITE。同样，§6.3.3.1.23 第 5 项写从收到的 SIP 请求复制位置正文，持续变化条款没有另指定用哪条请求作来源。

## 两份缓存，一份记符合，一份记未回 2xx

- **符合条件的名单：**主流程第 3 项要求 CF 缓存临时组身份及符合条件的 MCPTT 用户名单。这里没把收到 2xx 设成前提。
- **符合条件但未回 2xx 的名单：**收到对前述出站告警通知的 SIP 2xx 后，CF 须缓存临时组身份及这份单独的名单。已经不符合的人，即使没回 2xx，也不属于这一份名单。

两份缓存都随这次临时组告警保存。这里看的是 CF 所发告警**通知**的 SIP 2xx，不是 [CF 回给 PF 成员变化请求的 200](adhoc-group-alert-pf-membership-change.md)，也不证明用户已读或按下确认键。第 2 段没有规定要等齐几条响应、何时算没回，或是否补发。依据：[§12.1A.3.3 主流程第 3 项及 SIP 2xx 段第 1 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=568)。

## 谁能拿到名单，哪条消息带名单？

在上述 SIP 2xx 段，CF 须按 [§6.3.3.1.13.10](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=141) 判断接收名单的权限。授权条款的前提是 CF 已收到 MCPTT 正文带 `adhoc-alert-ind=true` 的 **SIP 请求**。此前提下，查被检查用户自己的 MCPTT ID 所对应的用户档：

- `ruleset` 中 `allow-to-recv-adhoc-group-emergency-alert-participants-info=true`：获准。
- 值为 `false` 或缺少该元素：不获准。

收到的 2xx 是响应，不代替授权条款中的请求，也不意味着每次符合情况变化都要再发一条标志为 `true` 的启动请求。

对**每位确定获准的新用户**，CF 须另按 [§6.3.3.1.24](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=146) 生成 SIP MESSAGE，按 TS 24.229 发送。这条 MESSAGE 与给变化用户的告警通知共享几处寻址字段：

| 位置 | 告警通知与名单 MESSAGE 各自怎么填 |
| --- | --- |
| SIP `Request-URI` | 各自目标用户关联的终接参与 MCPTT 功能（PF）的公共服务身份（PSI）。跨信任域时可标识伙伴系统的入口网关。 |
| `P-Asserted-Identity` | CF 的 PSI。 |
| MCPTT 正文 `mcptt-request-uri` | 各自的目标用户 MCPTT ID。 |
| MCPTT 正文 `mcptt-calling-group-id` | 告警所在的临时组身份。 |

两个构造条款都要求 `Accept-Contact` 的 `g.3gpp.mcptt` 和携 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref`，各带 `require`、`explicit`。告警通知所引 §6.3.3.1.11 第 6 项还写 `P-Asserted-Service` 带该 ICSI；名单构造 §6.3.3.1.24 没有另列这一头。

名单 MESSAGE 的 MCPTT 正文 `anyExt` 含 `adhoc-alert-participant-list`（临时组 **全部**成员，不管是否确认）、`adhoc-alert-participant-not-ack-list`（同组里未确认的成员）和 `call-participants-criterias`（§17.4.6.1 所确定的告警条件）。§6.3.3.1.24 注 6 把两份名单指向 §12.1A.3.1 和 §12.1A.3.3 的缓存；持续处理中的两份名单分别在上面两个步骤形成。例：甲、丙都符合且属于该组，CF 收到甲的 2xx、丙未回，两人都在总名单；只把丙归进未回名单。名单写进**新请求的正文**，不写在告警通知的 2xx 里。

[CF 受理告警发起后](adhoc-group-alert-initial-authorization-cf.md)（§12.1A.3.1 第 4 项）及 [CF 处理条件修改后](adhoc-group-alert-participant-criteria-cf.md)（§12.1A.3.7 第 5 项），都指向 §12.1A.3.3 的持续处理。本条的起点是 CF 获知符合情况变化；它没写必须先有进行中的组呼。收到告警后如何呈现或改变本地状态，见[客户端处理通知](adhoc-group-alert-notification-client.md)，不要把那里的 SIP 200 当成名单权限。

选人是否需要查询 PF、撤销时如何停查询，见[确定参与者和停止确定](adhoc-group-alert-participant-determination.md)。

依据：3GPP TS 24.379 V19.4.0，主条印刷页 566–567，构造、权限及条件回指按上文链接。[结构化条件](adhoc-group-alert-ongoing-notifications.json)。
