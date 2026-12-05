# PF 何时从出站 SIP 请求中移除位置正文？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.5。参与 MCPTT 功能（PF）收到 SIP 请求，先查身份，再查服务标记和位置正文。身份层两项满足任一；消息层三项必须全满足。

## 身份层：发件身份不关联本地服务用户，或正文指向本地服务用户

PF 收到 SIP 请求，先判断第一组条件。

两项满足其一即可进入消息层检查。① `P-Asserted-Identity` 标识的公共用户身份不关联任何由本 PF 服务的 MCPTT 用户。② 请求含 `Content-Type` 为 `application/vnd.3gpp.mcptt-info+xml` 的 MIME 正文，其中的 `<mcptt-request-URI>` 含一个 MCPTT ID，该 ID 标识本 PF 服务的 MCPTT 用户。第二项查的是业务正文里的 ID，不是 SIP 请求行的 Request-URI。（§13.2.5；第一组条件 1)、2)：P-Asserted-Identity 与 mcptt-info 正文两个分支）

## 消息层：两个服务标记都在，且位置正文含 Request 或 Configuration

身份层至少有一项成立。

还须同时满足三项：① `Accept-Contact` 有 `g.3gpp.mcptt` 媒体特性标记；② `Accept-Contact` 有 `g.3gpp.icsi-ref` 标记，值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；③ 请求有 `application/vnd.3gpp.mcptt-location-info+xml` MIME 正文，其中含 `<Request>` 或 `<Configuration>`。例如，位置正文只含 `<Report>` 时，即使身份和两个标记都匹配，也不满足第三项。（§13.2.5；then, when 后的 1)–3)：两个 Accept-Contact 条件及位置正文的二选一条件）

## 动作：从出站 SIP 请求中移除位置 MIME 正文

身份层满足任一分支，且消息层三项全部成立。

PF 须从出站 SIP 请求中移除 `application/vnd.3gpp.mcptt-location-info+xml` 正文。注意两个相似的类型：`mcptt-info+xml` 在第二条身份分支中用来识别用户；末句要求移除的是 `mcptt-location-info+xml`。（§13.2.5；末句：shall remove 与 outgoing SIP request）

## 适用边界

本条规定的是移除出站请求中的位置正文，不是拒绝整条请求。适用对象写的是 SIP request，不限于 SIP MESSAGE。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查正常按需位置请求：发给哪个 URI，谁的 MCPTT ID 写进正文](request-current-location-from-mcptt-client.md)
- [查正常下发配置时 PF 使用的 SIP 字段和配置正文](mcptt-location-reporting-configuration-to-client.md)
