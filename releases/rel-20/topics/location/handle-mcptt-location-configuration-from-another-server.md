# 另一台 MCPTT 服务器请求改位置上报配置：为何已回 200 OK，仍有目标不会收到配置？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.2B：另一台 MCPTT 服务器发来携带位置上报配置请求的 SIP MESSAGE，由接收侧的 MCPTT 参与功能处理。

## 资源不足或有拥塞风险：可回 500，但必须跳过后续步骤

接收侧因资源不足而无法处理请求，或存在拥塞风险。

参与功能可以用 SIP 500（Server Internal Error）拒绝请求；如果回 500，可以按 RFC 3261 加入 Retry-After 头字段。在上述条件下须跳过本条其余步骤，不能把拒绝响应或 Retry-After 当作必发。（§13.2.2B；步骤 1：资源条件、两个 may 和 shall skip）

## 先认出请求用户，再对收到的 MESSAGE 回 200 OK

未进入步骤 1 的资源或拥塞分支。

参与功能从入站 MESSAGE 的 `application/vnd.3gpp.mcptt-info+xml` 正文读取 `<mcptt-calling-user-id>` 里的 MCPTT ID，以此确定请求用户的 MCPTT ID；随后按 TS 24.229 对该 MESSAGE 发送 SIP 200 OK。此时尚未逐个检查目标，200 OK 不代表任何目标已授权或已应用配置。（§13.2.2B；步骤 2、3；步骤 4 随后才开始逐目标处理）

## 逐个目标查：是目标用户授权请求用户，不是发来 MESSAGE 的服务器替它授权

参与功能已对服务器间 MESSAGE 发出 200 OK，开始处理请求中的目标。

目标客户端由 `application/resource-lists+xml` 正文中 `<resource-lists>` → `<list>` → 各 `<entry>` 的 `uri` 属性标识。对每个目标，检查被请求的 MC 用户是否授权请求方 MC 用户替换或修改位置上报配置。授权失败就对该目标静默忽略，不再为该客户端执行余下步骤；通过才对该客户端继续 §13.2.2 的配置流程。其他目标仍各自判断。（§13.2.2B；步骤 4 的目标列表；4 i)、其后的注及 4 ii) 转 §13.2.2）

## 适用边界

本条处理的是服务器间请求，不是读取当前位置。目标如何授予权限不在本规范范围内。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [另看 Stage 2：跨系统临时改配置时，两侧 LMS 和 LMC 分别做什么](cross-system-temporary-location-configuration-procedure.md)
- [查原 PF 如何构造对方收到的转发消息](mcptt-client-request-to-change-location-reporting-configuration.md)
- [查对端请求通过逐目标授权后怎样下发](mcptt-location-reporting-configuration-to-client.md)
