# 组呼 INVITE 带位置报告：控制功能必须记下位置吗？

**不必。** 控制 MCPTT 功能（CF）收到在网预安排或 ad hoc 组呼的 SIP INVITE，且处理到下表的位置步骤时，看的是**这条 INVITE 实际带来的正文**：MIME 类型须为 `application/vnd.3gpp.mcptt-location-info+xml`，其 `<location-info>` 根元素内须有 `<Report>`。两处原文都用 **can remember**：CF 能记下该根元素中的位置信息，不是必须保存。

| 收到哪种组呼邀请 | 位置步骤在哪里 |
| --- | --- |
| 预安排组呼，§10.1.1.4.2 | 第 9 步先判断这组是否已有通话。第 **13** 步处理来话中的位置，随后才分为第 14 步的“尚未进行”和第 15 步的“已在进行”。位置步骤不限于新建组呼。 |
| ad hoc 组呼，§17.4.2.2 | 第 13 步须先创建 ad hoc 组会话并分配 MCPTT 会话标识；第 **14** 步才处理来话中的位置。无需靠这份报告才能建会。 |

**客户端何时必须带，和 CF 收到后能做什么，是两个问题。** 在按需预安排组呼的发起端，§10.1.1.2.1.1 第 16 步规定：如果需要隐式话权请求，客户端须按 §6.4 表明该请求。此时若主叫 MCPTT ID 对应用户配置的 `<ruleset>` 中 `<allow-location-info-when-talking>` 为 `true`，第 16(a) 步还要求在初始 INVITE 中加入上述位置正文和 `<Report>`。这两个发端条件不是 CF 的位置检查；仅凭 CF 收到的报告，不能反推出报告由哪一端生成，也不能把这个发端例子套用到 ad hoc 客户端。

例如，CF 收到的 INVITE 只有普通业务正文 `application/vnd.3gpp.mcptt-info+xml`，或位置正文的根中没有 `<Report>`，都不满足上述位置步骤。这两步没有因此要求拒绝呼叫。反过来，报告格式符合也不证明 CF 已经保存或分享位置：条文没有要求现场测位，没有规定存储介质或保留期限，也没有让 CF 把这份报告发给 LMS。要查向 LMS 上报的事务，见[收到 201 能确认什么](../location/lms-location-report-publish.md)。

**依据：**3GPP TS 24.379 V19.4.0，Stage 3。[预安排组呼客户端入口，印刷页 268](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=269)；[第 16(a) 步，页 269](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=270)；[预安排组呼控制侧第 9、13、14 步，页 295](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=296)及[第 15 步，页 297](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=298)；[ad hoc 控制侧第 13、14 步，页 673](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=674)。其他建立条件分别见[预安排组呼发起](prearranged-origination.md)和[显式名单 ad hoc 组呼](adhoc-explicit-list-establishment.md)。
