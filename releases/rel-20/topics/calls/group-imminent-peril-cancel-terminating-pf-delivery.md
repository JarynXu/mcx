# 终止侧参与功能怎样把组紧迫险情撤销通知送到成员，又怎样回复控制功能？

这条在网流程用于**组内没有正在进行的 MCPTT 会话**时撤销组的紧迫险情状态。终止侧参与 MCPTT 功能（PF）收到给成员的撤销通知后，处理的是两跳：向成员客户端发 SIP MESSAGE，再向控制 MCPTT 功能回复。它不处理[发起用户请求撤销](group-imminent-peril-cancel-client-request.md)的那一跳。

**通知发给谁？** 终止侧 PF 须读入站 MESSAGE 的 `application/vnd.3gpp.mcptt-info+xml` 正文，从 `<mcptt-request-uri>` 取成员的 MCPTT ID，查它与公共用户身份（PUI）的绑定。找不到绑定，须用 SIP 404 拒绝请求。另有一个更早的可选分支：若因资源不足无法处理，或存在拥塞风险，PF 可以用 SIP 500 拒绝并停止；500 中可以按 RFC 3261 带 `Retry-After`。

查到绑定后，PF 须按 §6.3.2.2.11 生成出站 MESSAGE。其 SIP `Request-URI` 填该成员的 **PUI**；`P-Asserted-Service` 填按 TS 24.229 编码的 MCPTT ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。PF 按 TS 24.229 向客户端发送这条 MESSAGE。不要把入站正文里的 MCPTT ID 原样当作出站 SIP 地址。

**客户端响应怎么回？** 若客户端回 **2xx**，终止侧 PF 须按 TS 24.229 **另生成 SIP 200 (OK)**，发给控制功能，不是转发收到的 2xx。若客户端回 **4xx、5xx 或 6xx**，PF 则须把收到的那个响应转发给控制功能。收到 200 能否据此判断终端已改变组状态，见[客户端收到撤销通知后的处理](group-imminent-peril-cancel-client-notification.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3。§10.1.6.1 给出组内无会话的适用范围；§10.1.6.3.2.1 步骤 1–6 与末尾响应段规定终止侧处理；出站地址见其步骤 4 所引 §6.3.2.2.11 步骤 2。
