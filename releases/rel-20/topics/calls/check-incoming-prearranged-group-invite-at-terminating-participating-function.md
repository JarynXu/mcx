# 被叫侧参与功能收到预安排组呼 INVITE：为什么会回 500、403、480 或 404？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.2。被叫侧参与 MCPTT 功能（T-PF）收到供其处理的 SIP INVITE。本节同时适用于按需会话和预建立会话；判断者是服务被叫的参与功能，不是被叫客户端。

## 资源不足或有拥塞风险：可回 500；优先指示不是强制放行

T-PF 因资源不足无法处理来件，或存在拥塞风险。

T-PF 可以拒绝 INVITE，回 SIP 500；可按 RFC 3261 在 500 中带 Retry-After。若这样拒绝，就不得继续余下步骤。注 1 说明：若来件 `application/vnd.3gpp.mcptt-info+xml` 正文中的 `<emergency-ind>` 或 `<imminentperil-ind>` 为 `true`，T-PF 可按本地策略选择接受。这是资源检查处的选择，不替代后面的检查。（§10.1.1.3.2；定义 1)、2)；适用会话类型、接收条件、步骤 1) 与注 1）

## Contact 缺 isfocus：回 403，Warning 104

T-PF 检查入站 INVITE 的 Contact 头中是否含有 isfocus 媒体特性标签。

如果没有这个标签，须回 SIP 403 (Forbidden)，按 §4.4 把 Warning 文本设为 `104 isfocus not assigned`，并停止余下步骤。（§10.1.1.3.2；步骤 2)：Contact 的 isfocus 标签及拒绝条件）

## 尚未从被邀请客户端收到接听设置：回 480，Warning 146

T-PF 尚未按 §7.3.3 或 §7.3.4 从被邀请的 MCPTT 客户端收到 `application/poc-settings+xml` 正文中的 Answer-Mode Indication。

须回 SIP 480 (Temporarily Unavailable)，按 §4.4 把 Warning 文本设为 `146 T-PF unable to determine the service settings for the called user`，然后停止。检查的是客户端此前提供的业务设置；不能只凭当前 INVITE 缺少 Answer-Mode 头就判 480。（§10.1.1.3.2；步骤 3)：此前是否收到被叫客户端的 Answer-Mode Indication）

## 用业务正文里的被叫 MCPTT ID 查绑定；不存在才在此步回 404

T-PF 已走到被叫身份绑定检查。

须从入站 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中取 `<mcptt-request-uri>` 里的 MCPTT ID，用它查 MCPTT ID 与公共用户身份的绑定。取值处不是 SIP 请求行的 Request-URI。绑定不存在，须回 SIP 404 (Not Found)；绑定存在，继续后续步骤。这一步没有另列绑定过期或 Warning 141。（§10.1.1.3.2；步骤 4)–5)：查询依据、绑定不存在及否则继续）

## 适用边界

这里只处理被叫侧的入口检查。查到用户绑定意味着继续本节，不证明用户已接听，也不表示媒体已接通。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照主叫侧的身份检查：主叫从 P-Asserted-Identity 查绑定，条件与此不同。](admit-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [转到被叫客户端：到达终端后如何决定是否接听。](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
- [通过被叫侧检查后，查何时走自动或手动接续](choose-auto-or-manual-commencement-at-terminating-participating-function.md)
- [查始发侧重邀的响应，不与被叫初始来话混用](return-success-or-forbidden-for-served-client-group-reinvite-at-pf.md)
