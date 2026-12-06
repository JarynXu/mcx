# 别名与组的绑定请求经过参与功能时，谁核对用户，谁的身份发给控制功能？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§9A.4.2.2.1–.2。参与 MCPTT 功能接收客户端的请求，为控制 MCPTT 功能生成另一条 SIP MESSAGE，再处理该请求的应答。

## 收到客户端请求：资源不足或有拥塞风险时，可以拒绝

参与功能收到发起侧处理的别名与组绑定请求。总述说的是绑定和解绑；§9A.4.2.2.2 开头引用的请求名称只写了 binding。

参与功能若因资源不足而不能处理，或存在拥塞风险，可用 500 Server Internal Error 拒绝并跳过后续处理。它可以在 500 中带 RFC 3261 的 Retry-After，不是每次都要拒绝或都要给重试时间。（§9A.4.2.2.1、§9A.4.2.2.2；总述的接收职责；入口请求名；请求处理步骤 1)）

## 404 / 141 查的是身份绑定，不是别名与组的绑定

请求继续处理，参与功能要确定发起人的 MCPTT ID。

须从入站 P-Asserted-Identity 中的公共用户标识（PUI）确定主叫用户的 MCPTT ID。注 1 说明两者在业务授权时绑定（§7.3）。若找不到该身份绑定，或已有绑定已过有效期，须回 404 Not Found，Warning 文本以 141 标明参与功能不认识该用户，并停止。（§9A.4.2.2.2；请求处理步骤 2)、注 1、步骤 3)）

## 403 / 176：身份已确定，但用户配置不允许绑定或解绑

MCPTT 信息正文的 `<request-type>` 为 `fa-group-binding-req`。

检查 MCPTT 用户配置档（TS 24.484）中 `<ruleset>` 的 `<allow-functional-alias-binding-with-group>`。元素不存在或值为 `false`，须回 403 Forbidden，带以 176 开头的未获绑定或解绑授权的 Warning 文本，并停止。（§9A.4.2.2.2；请求处理步骤 4)、4)a)）

## 目标不清的两条 403：不要把两个 Warning 都写成 177

同一 `fa-group-binding-req` 分支还要检查组列表与 MCPTT 信息正文中的元素。

步骤 4)b) 与 4)c) 的缺失条件都写作“does not contain A or B and C”：A 是 `application/resource-lists+xml` 正文；B 是 MCPTT 信息正文中的 `<binding-ind>`；C 在 b) 是 `<binding-fa-uri>`，在 c) 是 `<unbinding-fa-uri>`。相应条件成立时，须回 403 并停止，两段 Warning 文本都表示无法确定目标别名或组，但 b) 的文本没有数字前缀，c) 的文本以 177 开头。这两步没有写用 `binding-ind=true/false` 选择 b) 或 c)。（§9A.4.2.2.2；请求处理步骤 4)、4)b)、4)c) 的缺失条件和 Warning 文本）

## 向控制功能发新 MESSAGE：目的地址、头字段和正文区分三种身份

前面的检查未终止处理，参与功能生成另一条 MESSAGE（TS 24.229、RFC 3428）。

Request-URI 须设为与发起用户 MCPTT ID 关联的别名与组绑定业务的控制功能公共服务标识（PSI）。发出的 P-Asserted-Identity 填参与功能自己的 PSI，不是把入站用户的 PUI 照抄过去。参与功能须复制收到的 `application/vnd.3gpp.mcptt-info+xml` 正文到出站的 F.1 格式正文，且将 `<mcptt-Params>` 内的 `<mcptt-calling-user-id>` 设为步骤 2) 确定的用户 MCPTT ID；还须复制 `application/resource-lists+xml` 正文。（§9A.4.2.2.2；请求处理步骤 5)–7)、9)–11)；步骤 2) 的主叫身份）

## 只有已激活的附带别名才保留；两个 Accept-Contact 均带 require 和 explicit

参与功能补全要发送的 MESSAGE。步骤 8) 针对入站正文中的 `<functional-alias-URI>`，不是步骤 4) 所检查的目标别名元素。

若收到该元素，须针对该 MCPTT ID 查其别名状态：已激活则在出站正文写入收到的值，否则不带此元素。出站须带两条 Accept-Contact：一条含 `g.3gpp.mcptt`，另一条含 `g.3gpp.icsi-ref`，值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；两条都带 `require` 和 `explicit`。须把同一 ICSI 写入 P-Asserted-Service，按 TS 24.229 发送。（§9A.4.2.2.2；请求处理步骤 8)、12)–15)）

## 下游回 2xx 时重新生成 200，回 4xx、5xx 或 6xx 时转发错误

参与功能收到它在步骤 15) 发出的 MESSAGE 的响应。

收到 2xx，参与功能须按 TS 24.229 生成 200 OK，把自己的 PSI 写入这条响应的 P-Asserted-Identity，再将 200 发给客户端。收到 4xx、5xx 或 6xx，则须把错误响应转给客户端。前一种不是照转任意 2xx 状态码；本段没有同样规定 3xx 的处理。（§9A.4.2.2.2；收到 2xx 的步骤 1)、1)a)、2)；最后一段收到 4xx、5xx 或 6xx）

## 适用边界

本节不规定参与功能怎样持久化绑定，也没有规定它必须用哪条 SIP 请求查别名激活状态。拒绝条件中未写的布尔分支，不补成实现规则。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照 Stage 2：一次绑定或解绑在业务上要指明哪些用户、组和别名。](functional-alias-group-binding-information-flows.md)
- [查 Stage 2：绑定存在哪里，绑定和组归属有什么区别。](functional-alias-group-binding-procedures.md)
- [另查如何订阅一个用户的别名激活状态；本节不要求步骤 8) 必须发起该订阅。](subscribe-to-verify-mcptt-user-activation-at-alias-owner.md)
- [查客户端发来的绑定请求格式](bind-activated-functional-alias-to-mcptt-groups-from-client.md)
- [查客户端发来的解绑请求格式](send-mcptt-functional-alias-group-unbinding-from-client.md)
- [查控制功能怎样判定冲突及更新绑定](process-functional-alias-group-binding-at-controlling-function.md)
