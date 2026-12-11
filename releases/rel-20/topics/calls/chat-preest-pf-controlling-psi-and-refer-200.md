# 预建立聊天组呼：REFER 不带关联组标识时，参与功能怎样找控制方，何时给客户端回 200？

始发侧参与 MCPTT 功能收到客户端的 SIP REFER。若 `application/vnd.3gpp.mcptt-info+xml` 正文没有 `<associated-group-id>`，本分支判定**资源列表里的组标识**既不是临时组标识（TGI），也不是基于预配置组重组所得的组标识。具体取值时，沿 `Refer-To` 的 `cid` URL 找到 `application/resource-lists+xml` 正文，再读 `<resource-lists>/<list>/<entry>` 的 `uri` 属性。

参与功能须确定与该组标识关联的控制 MCPTT 功能的公共服务标识（PSI）。查不到控制功能时，须对 **REFER** 回 SIP 404 (Not Found)，依 §4.4 携带 `Warning` 文本 `142 unable to determine the controlling function`，并停止后续步骤。

PSI 可以标识主系统或伙伴系统的控制功能。如果控制功能在不同信任域的伙伴系统，PSI 也可以标识**伙伴系统的入口网关**。主系统可以让请求经过**自己的出口网关**；这不等于要把出口网关写成请求目的地。怎样确定控制功能或伙伴入口网关的 PSI、怎样在主系统经出口网关选路，本规范都没有规定。

找到控制方后，参与功能须先按 TS 24.229 将 REFER 的 **200 (OK)** 发往客户端。注 11 说明，响应中的 `Refer-Sub: false` 表示没有为该 REFER 创建隐式订阅。参与功能接着才[生成发往控制侧的 INVITE](chat-preest-pf-invite-fields-and-location.md)，所以这条 200 不能拿来证明下游已接受组呼。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.2.1，无关联组标识分支引句、步骤 1–3、注 6–11。引句写作 `application/resource-lists`；步骤 1、5 定位具体消息体时写作 `application/resource-lists+xml`。若来件含关联组标识，见[重组组标识与非控制功能分支](chat-preest-pf-refer-associated-group-invite.md)。客户端如何处理 REFER 的响应，另见[客户端一侧的流程](chat-preest-refer-result-reinvite-and-release.md)。
