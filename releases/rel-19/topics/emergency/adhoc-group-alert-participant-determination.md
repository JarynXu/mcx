# MCPTT 临时组告警：谁确定参与者，撤警时停什么？

**控制 MCPTT 功能（CF）可以自己选人，不必每次都向参与 MCPTT 功能（PF）要名单。撤警获准后，先停这次告警的参与者确定，不必等正在进行的组呼结束。** 这里分开三件事：谁符合条件、谁收到告警、何时清临时组的缓存。

| 做什么 | CF 的告警入口 | PF 的告警入口 |
| --- | --- | --- |
| 确定参与者 | [§12.1A.3.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=568) → §17.4.6.1 | [§12.1A.2.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=562) → §17.3.6.1 |
| 停止确定 | [§12.1A.3.5](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=568) → §17.4.6.2 | [§12.1A.2.5](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=562) → §17.3.6.2 |

## CF 可以本地选人，也可以向选定的 PF 查询

CF 判定[发起告警的请求获准](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=565)后，第 3(b)(ii) 项要求确定参与者并发告警；CF [处理修改条件的请求](adhoc-group-alert-participant-criteria-cf.md)到第 3(a) 项也引用同一入口。两处均指向 §12.1A.3.4。[§17.4.6.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=680) 允许 CF 按本地策略确定符合条件的用户，也允许它建立一份要询问的终接 PF 列表。只有实际选进列表的 PF 才进入这里的发请求步骤。

CF 对每个选中的 PF 发 SIP MESSAGE：正文 `mcptt-request-uri` 是临时组身份，`anyExt/req-type` 是 `get-userlist-adhoc-group-call-request`。下层第 5(b)(i) 项写查询条件源于收到的 SIP **INVITE**，或按本地策略修改；上层是 SIP **MESSAGE**。不能把回指读成告警一定先建呼，也不能静默改成“原样复制本次 MESSAGE 的条件”。

## 查询的 200 和另发的名单是两条消息

PF 收到指定查询，走 [§17.3.6.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=667)：用入站条件和本地策略确定符合的用户。资源不足导致无法处理，或有拥塞风险时，可回 500，可附 `Retry-After`；无法确定符合条件的用户时须回 403、带 Warning 187 并停止处理该请求。

未拒绝时，PF 先给原查询回 200。然后保存符合者的 MCPTT ID 列表，适用时保存功能别名；另存组 ID 和条件，供持续判断谁刚符合、谁不再符合。PF 另发一条带 `application/resource-lists+xml` 的结果 MESSAGE，正文 `resp-type=get-userlist-adhoc-group-call-response`。CF 的结果处理要求此类型，且正文组身份要匹配原查询。查询收到 2xx，不等于 CF 已拿到名单。

CF 收到某 PF 对查询的 4xx、5xx 或 6xx，按 §17.4.6.1 视该 PF 服务的用户不可用，并从查询列表移除该 PF；注 6 允许实现先重试再移除。这是**该 PF**的结果，不是把整个告警判失败。匹配的结果 MESSAGE 进入组呼用语描述的名单结果处理，不是给终端的告警通知，也不是[发给获准者的临时组告警名单](adhoc-group-alert-ongoing-notifications.md)。寻址、名单字段等共用步骤见[普通组呼的确定过程](../groups/adhoc-criteria-membership-lifecycle.md)，不沿用该页限定普通建呼的入口条件。

## 撤警时停确定，不等于结束组呼

[§12.1A.3.2 第 4(a) 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=566)把停止确定放在**撤销获准**分支。它并没有写“通话结束才停止”。例如 G 上还有组呼，撤销获准后仍走停止确定；同条[第 4(h) 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=567)另管 CF 的临时组缓存，没有正在进行的通话时，或正在进行的临时组呼终止时才清。

1. **CF 停查询。** 按 [§17.4.6.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=681) 给已建列表中的终接 PF 发 SIP MESSAGE，`mcptt-request-uri` 写临时组身份，`anyExt/req-type=adhoc-group-call-release-notification-request`。第 7 项在发送之后要求删除所建 PF 查询列表，没要求等齐停止请求的 2xx。之前只在本地选人，条文没有要求为停止再向所有 PF 广播。
2. **PF 停匹配。** 收到这个停止请求，按 [§17.3.6.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=668) 停止判断哪些用户符合或不再符合条件，清除所存组 ID、条件和已确定用户的 MCPTT ID 列表，再回 SIP 200。虽然请求类型带 `release`，这条 SIP MESSAGE 不是 SIP BYE，回 200 也不是组呼结束或终端已收到撤警的证据。

这里只说明确定和停确定的入口。撤销的验权、逐成员通知、两类回执和组缓存另见[CF 受理撤销](adhoc-group-alert-cancellation-cf.md)。PF 判断出有用户增减，要通知 CF 时，见[PF 发起的成员变化](adhoc-group-alert-pf-membership-change.md)；CF 获知变化后怎样给终端发告警，则见[变化通知和回执](adhoc-group-alert-ongoing-notifications.md)。

依据：3GPP TS 24.379 V19.4.0，印刷页 561、564–568、666–667、679–681。[结构化条件](adhoc-group-alert-participant-determination.json)。
