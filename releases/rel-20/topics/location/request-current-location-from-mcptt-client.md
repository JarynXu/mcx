# 参与 MCPTT 功能向终端要位置：SIP MESSAGE 发给谁，正文写谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.3.1：参与 MCPTT 功能（PF）请求 MCPTT 客户端上报自身位置。这里构造的是按需位置请求，不是下发上报规则。

## SIP 请求投给客户端，业务正文标识 MCPTT 用户

PF 需要请求 MCPTT 客户端上报它自己的位置。

PF 须按 TS 24.229 和 RFC 3428 生成 SIP MESSAGE 请求。请求行的 `Request-URI` 填与客户端身份对应的 URI；`application/vnd.3gpp.mcptt-info+xml` 正文中的 `<mcptt-request-uri>` 填该用户的 MCPTT ID。本步没有把请求行 URI 进一步限定为公共用户身份（PUI）。（§13.2.3.1；首段及步骤 1、3：生成 MESSAGE、客户端的 URI、用户的 MCPTT ID）

## 位置正文用 Request，表示向终端索取位置

除标识用户的 MCPTT 信息正文外，PF 还须写入位置消息体。

位置正文的 MIME 类型是 `application/vnd.3gpp.mcptt-location-info+xml`。根元素 `<location-info>` 内须含 `<Request>`。这里发的是索取位置的请求，不是用 `<Configuration>` 改动以后何时上报的规则。（§13.2.3.1；步骤 4：位置正文类型、根元素和 Request 子元素）

## 两个头字段标明 MCPTT 业务，然后发出 MESSAGE

PF 构造这份发往目标客户端的位置请求。

`Accept-Contact` 的 `g.3gpp.icsi-ref` 须设为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，并按 RFC 3841 带上 `require` 和 `explicit`。另一个头字段 `P-Asserted-Service` 须填写同一个 URN。PF 须按 TS 24.229 发出请求。（§13.2.3.1；步骤 2、5、6：Accept-Contact、P-Asserted-Service、发送）

## 若线索是功能别名，可先找出激活它的用户

PF 要识别激活了某个功能别名的用户时。

条末注说明，PF 可以先识别这些用户；要了解某个 MCPTT ID 激活了哪些功能别名，可参考 §9A.2.2.2.8 的过程。这是查找用户的线索，不是要求每次发位置请求前都查别名。（§13.2.3.1；条末 NOTE：别名激活关系及所指过程）

## 适用边界

本条止于 PF 发出请求，不规定终端须在多久内回报，也不能据此判定已收到位置。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [同版 Stage 3：对照下发规则时的 Request-URI 和 Configuration 消息体](mcptt-location-reporting-configuration-to-client.md)
- [同版 Stage 3：按上报条件报告，还是由 PF 显式请求](mcptt-location-configuration-at-service-authorization-and-reporting-roles.md)
- [Stage 2 对照：单系统按需定位中 LMS 和终端各做什么](on-demand-location-reporting-procedure.md)
- [查终端识别请求、上报和重置计时器](mcptt-target-client-receives-location-information-request.md)
- [查由获授权客户端申请时的入口](handle-authorized-client-location-information-request.md)
- [查另一 MCPTT 服务器请求位置时的入口](answer-location-request-from-another-mcptt-server.md)
