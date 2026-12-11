# 会议事件 NOTIFY 发往所服务客户端时，参与功能把谁写进 Request-URI？

**写 MCPTT 用户的公共服务标识**（原文为 `public service identity of the MCPTT user`）。前提是参与 MCPTT 功能（PF）收到的 NOTIFY 位于 SUBSCRIBE 创建的对话内，目标是 PF 所服务的 MCPTT 客户端。PF 须把来件内容复制到出站 NOTIFY，按 TS 24.229 发出。客户端如何处理通知、可向用户显示什么，见[客户端的订阅与通知](conference-client-subscribe-and-notify.md)。

收到对这条 NOTIFY 的响应后，PF 须把响应内容复制到出站响应，按 TS 24.229 转发。**若是 200 (OK)，**PF 须用所收 200 的 Contact 中的会话标识构造一个 MCPTT 会话标识，放入出站响应。

两种 200 的规则措辞不同。[SUBSCRIBE 的 200](conference-pf-subscribe-session-mapping.md) 明确把**映射**所得的标识放入出站 **Contact**。NOTIFY 的 200 明确从**入站 Contact** 取值，说的是据此**构造**标识并放入出站响应，没有点名出站头字段，也没有规定构造算法。

要查哪些变化触发通知，见[控制功能发送通知](conference-control-notification-triggers.md)或[非控制功能发送通知](conference-ncf-notify-membership-change.md)；本页只说明通知到达参与功能之后的转交。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.3，接收 NOTIFY 请求的步骤 1–3 及 NOTIFY 响应处理步骤 1–3。
