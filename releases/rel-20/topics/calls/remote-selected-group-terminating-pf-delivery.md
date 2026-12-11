# 远程换组时，终止侧参与功能把 MESSAGE 送给谁？SIP 响应回给谁？

在网远程换组有两次业务投递：换组指令送给要切换组的用户，[结果 MESSAGE](remote-selected-group-target-outcome-message.md)送回原请求用户。**终止侧参与 MCPTT 功能（PF）查的是这一次的收件人**。它读取来件 `application/vnd.3gpp.mcptt-info+xml` 正文里的 `<mcptt-request-uri>`，用其中的 MCPTT 用户 ID 查对应的公共用户身份（PUI）。[控制功能发往终止侧的寻址规则](remote-group-selection-controlling-function-route-and-reply.md)解释了为什么这里不是组 ID。

| 条件 | 终止侧 PF 怎么做 |
|---|---|
| 因资源不足无法处理，或存在拥塞风险 | 可以用 SIP 500 拒绝并结束这条处理路径；500 中可以按 RFC 3261 携带 `Retry-After`。 |
| 没有查到 MCPTT ID 与 PUI 的绑定 | 必须以 SIP 404 拒绝。 |
| 查到绑定，继续投递 | 必须按 §6.3.2.2.11 生成发往收件人客户端的 MESSAGE。该通用过程的步骤 2 把收件人的 **PUI** 填入出站 **SIP Request-URI**。本节还要求在出站 `P-Asserted-Service` 中写入按 TS 24.229 编码的 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`，并按 TS 24.229 发送。 |

收到出站 MESSAGE 的 **SIP 2xx**，终止侧 PF 必须把收到的 2xx 转发给**控制 MCPTT 功能**，不在这里另生成 200。收到 **4xx、5xx 或 6xx** 也转发给控制功能。不要把它和[发起侧 PF 向客户端的应答](remote-group-selection-originating-pf-forward-and-reply.md)混在一起。SIP 2xx 只回答本跳事务；[原请求客户端判断换组是否成功](remote-group-selection-client-request-and-outcome.md)，要看另一次 MESSAGE 的业务结果。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.3.2 步骤 1–6 及末尾两个响应段；步骤 4 引用的出站寻址规则见 §6.3.2.2.11 步骤 2。
