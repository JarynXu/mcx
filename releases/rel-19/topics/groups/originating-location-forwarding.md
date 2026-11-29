# 预安排组呼：发起参与功能何时复制位置，何时用已有位置补报告？

按需发起时，发起参与功能（O-PF）收到 **INVITE**；用预建立会话发起时，收到 **REFER**。它发往控制功能（CF）的都是 **INVITE**。下面只看在网预安排组呼、且前序步骤没有拒绝请求的情况。

| O-PF 收到什么 | 适用入口 | 看哪几步 |
| --- | --- | --- |
| 按需 INVITE | `session-type=prearranged`，来话没有 `<associated-group-id>` | §10.1.1.3.1.1 第 7 步复制特定类型的正文，第 9 步处理隐式话权，第 10 步转发 INVITE。含该组标识的来话走另一分支。 |
| 预建立会话 REFER | §10.1.1.3.1.2 所述的 REFER：`Refer-To` 的 `cid` 引到名单中的预安排组条目，业务类型为 `prearranged` | 第 15 步按 §6.3.2.1.4 生成 INVITE，第 18a 步处理隐式话权，第 19 步转发 INVITE。不是把 REFER 转给 CF。 |

**隐式话权下，先看收到的报告，再看 O-PF 手头的位置。** 第 9 步和第 18a 步都先按 §6.4 判断：入站消息是不是在隐式请求给发起客户端授予话权？若是，取**主叫 MCPTT ID** 对应用户配置的 `<ruleset>`。只有其中的 `<allow-location-info-when-talking>` 为 `true`，下列两个动作才适用：

1. 入站消息已有 `application/vnd.3gpp.mcptt-location-info+xml` 正文，且其 `<location-info>` 根元素中有 `<Report>`：**须复制收到的整份位置正文**到出站 INVITE。按需从 INVITE 取，预建立从 REFER 取。
2. 否则，若 O-PF 已有这名发起客户端的位置：**须在出站 INVITE 中加入同类型的位置正文**，其中 `<location-info>` 内有 `<Report>`。例如，REFER 不带位置，但配置为 `true`、存在上述隐式话权请求且 O-PF 已有发起者的位置，此时就要补报告，不是让 O-PF 再测一次。

**为什么不能反推“配置为 false，出站就一定没有位置”？** 按需流程还有第 7 步：收到符合 §F.3 的上述类型正文、其内容尚未复制时，O-PF 须把内容复制进出站请求的同类型正文。这一步没有另列隐式话权、`<Report>` 或配置为 `true` 的条件。第 9/18a 步不触发，不等于应删除已有正文；第 7 步也没有说明它与第 9 步交会时如何覆盖、合并或生成第二份。不要把 INVITE 的第 7 步套给 REFER；预建立流程还引用了自己的 INVITE 构造程序。

处理到第 10/19 步就须按 TS 24.229 转发 INVITE，并不以补出报告为前提。**转发不证明对端已收，更不证明已保存。** 要判断 CF 收到后能记下什么，见[控制功能收到组呼位置报告](invite-location-report.md)；要查按需 INVITE 的目标和准入，见[普通预安排组呼的入口](prearranged-origination.md)。

**依据：**3GPP TS 24.379 V19.4.0。[按需分支，印刷页 280](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=281)、[第 7、9、10 步，页 281](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=282)；[预建立 REFER 入口，页 282](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=283)、[第 15 步，页 284](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=285)、[第 18a、19 步，页 285](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=286)。
