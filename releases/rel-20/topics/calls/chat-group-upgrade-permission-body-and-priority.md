# 受限聊天组呼要升级为紧急或紧迫险情，客户端怎样判权限、填 re-INVITE？

MCPTT 用户要求把聊天组呼升级为紧急组呼或紧迫险情组呼时，客户端须按 TS 24.229 及本条补充规定生成 SIP re-INVITE。按需会话和预建立会话都适用。

**生成请求不等于可以发送。** 步骤 1、2 都按 §6.2.8.1.8 判断用户是否有权进行这次升级。判断对象是用户要求的那一种组状态。如果无权升级到该状态，客户端宜向用户说明没有相应权限（should），且须跳过本条余下步骤（shall），包括后面的发送步骤。

通过权限检查后，两种升级都须带 `application/vnd.3gpp.mcptt-info+xml` 正文和 `Resource-Priority` 头，但步骤 3、4 引用的填写规则不同：

| 用户要求升级为 | MCPTT 信息正文 | 此分支的 Resource-Priority |
|---|---|---|
| 紧急组呼（步骤 3） | 按 §6.2.8.1.1 | 按 §6.2.8.1.2 |
| 紧迫险情组呼（步骤 4） | 按 §6.2.8.1.9 | 按 §6.2.8.1.12 |

表中是两条升级分支各自的引用。[后续步骤 8](chat-upgrade-reinvite-sdp-floor-location-and-send.md) 又单列了 `Resource-Priority` 并引用 §6.2.8.1.2；不能据步骤 4 判断步骤 8 对紧迫险情不适用，也不能从这些引用推导出具体头值或头字段数量。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.1.4 条首、步骤 1–4。组类型不同，若是预安排组呼，见[预安排组呼的升级流程](upgrade-ongoing-prearranged-mcptt-group-call-to-emergency-or-imminent-peril.md)。
