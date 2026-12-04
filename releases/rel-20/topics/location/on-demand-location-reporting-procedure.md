# 单系统按需定位：谁向终端要位置，终端报哪些信息？

Rel‑20 TS 23.280 V20.5.1（Stage 2），§10.9.3.2。仅适用于单个 MC 系统。位置管理服务器（LMS）向位置管理客户端（LMC）发请求；在图示流程中，报告由 LMC 返回 LMS。

## LMS 可以随时询问；本地配置和外部请求都可触发

在单个 MC 系统内，LMS 可以随时向 LMC 询问 MC 业务终端的位置。

LMS 决定发起即时位置请求。步骤 1 举了两类触发：一是配置，例如周期性位置信息定时器；二是其他实体的请求，例如另一名已获授权用户的 LMC，或 MC 业务服务器。在前一个外部请求例子中，该用户的 MC service ID 须在允许向其共享目标用户位置的名单内。外部实体可触发流程，但图中向目标 LMC 发请求的是 LMS。（§10.9.3.2；本条开头的注、首段及步骤 1–2；图 10.9.3.2-1 的 LMS 决策框及请求箭头）

## LMC 立即回报的是 LMS 指定且自己能提供的信息

步骤 2 中，LMS 向 LMC 发送位置信息请求。条文开头说请求可能触发立即上报（may trigger），不是保证每次请求都能拿到位置。

在步骤 3 所述的响应中，LMC 立即向 LMS 返回报告。报告范围由两个条件共同限定：LMS 指定了这项位置信息，且 LMC 能提供它。立即回应不等于必须重新测出坐标，也不表示未指定的信息都要上报。（§10.9.3.2；首段、步骤 2–3；图 10.9.3.2-1 的请求与报告箭头）

## 收到报告后，LMS 按上报的 LMC 更新或保存位置

步骤 4 以 LMS 收到报告为前提。

LMS 更新上报方 LMC 的位置；如果尚无这个 LMC 的位置信息，就为它保存本次上报的位置。如果报告带有可选的 MC service UE label（业务终端标签），LMS 把标签与这个 LMC 的位置信息一起存。（§10.9.3.2；步骤 4 的更新、原先无位置及可选终端标签三个句子；图 10.9.3.2-1 的 LMS 更新框）

## 适用边界

这是功能流程，不指定 SIP、HTTP 或具体 API，也不规定响应时限的数值、坐标的新鲜度或定位方式。图止于 LMS 处理报告，不给出原请求方一定收到位置的结论。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [即时请求的信息流：参与方与目标字段](immediate-location-request-participants-and-targets.md)
- [位置报告的信息流：按接收方区分身份字段](location-report-identities-by-recipient.md)
- [位置上报的角色和配置](location-reporting-roles-and-configuration.md)
- [客户端取消位置上报触发：目标是用户还是组？](client-triggered-location-cancel-for-users-or-groups.md)
- [客户端触发位置上报：按人和按组，为何走不同流程？](client-triggered-location-reporting-by-target.md)
- [单系统事件上报：谁下发规则，初次注册会不会触发，怎样停止？](single-system-event-location-reporting-and-cancellation.md)
