# 另一台 MCPTT 服务器发回位置报告：PF 检查哪些字段，报告转给谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.4.2 处理报告的回程：另一台服务器已经发来位置报告，接收侧的参与 MCPTT 功能（PF）要把报告交给原请求客户端。

## 先匹配位置内容类型，再检查报告正文

PF 收到来自另一台服务器的位置报告。

两个条件须同时满足：① `Content-Type` 头为 `application/vnd.3gpp.mcptt-location-info+xml`；② 同类型的 MIME 正文用 `<location-info>` 作根，包含 `<Report>`；条文把 `ReportID` 写作报告的属性，把 `<mcptt-reporting-uri>` 写作元素。只有内容类型匹配，还不足以进入本条的转发分支。（§13.2.4.2；起句、条件 1) 与 2)：来件来源、Content-Type、报告属性与元素）

## 更新投递地址，把报告转给原请求客户端

来自另一服务器的报告同时满足上述两个条件。

接收侧 PF 须更新 SIP 请求的 `Request-URI`，再把这份报告转给提出位置请求的 MCPTT 客户端。报告写的是被定位终端的信息，收件人却是发起查询的客户端。条末注指向 §13.2.3.3，那是对端 PF 转出报告的上一跳。（§13.2.4.2；then：更新 Request-URI 并转发；NOTE：另一 PF 转出报告的出处）

## 适用边界

本条指定转发对象，没有规定新 Request-URI 的具体值或推导方法。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [上一跳：对端 PF 怎样向请求方的 PF 发回报告，报告中写谁的 MCPTT ID？](answer-location-request-from-another-mcptt-server.md)
- [请求端：发起查询时怎样指定被定位的用户，并用标识关联返回的报告？](mcptt-client-request-position-by-user-list-or-activated-alias.md)
