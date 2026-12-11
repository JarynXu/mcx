# 谁能向非控制功能订阅组成组的会议状态？首次客户端订阅会触发什么？

非控制 MCPTT 功能（NCF）先检查收到的 SUBSCRIBE 指向哪个组、代表谁，再按**组成组自己的组文档**判断是否允许订阅。加入了组会话，并不等于有订阅权限。

进入 §10.1.3.5.1 常规分支需同时符合这些条件：

| 检查位置 | 要求 |
|---|---|
| `application/vnd.3gpp.mcptt-info+xml` 正文 | `<mcptt-request-uri>` 为组成组 ID；`<mcptt-calling-user-id>` 指向该组会话的一名参与者，或取值为临时组 ID。 |
| SIP 头 | `P-Asserted-Service` 含 `urn:urn-7:3gpp-service.ims.icsi.mcptt`（按 TS 24.229 编码，头字段见 RFC 6050）；`Accept` 含 `application/conference-info+xml`。 |
| 呼叫 | 收到请求的组呼不是作为广播组呼发起的。 |

**权限不允许：**NCF 须查组成组的 TS 24.481 组文档：`<on-network-allow-conference-state>` 是否允许 `<mcptt-calling-user-id>` 中的 MCPTT ID 订阅。若不允许，须返回 SIP 403 (Forbidden)，按 §4.4 使用 Warning 文本 `138 subscription of conference events not allowed`，然后停止。这里的 403 针对权限检查，不是任一入口条件不符时的通用响应。引句说请求由 NCF 接收，但拒绝步骤把请求名称写成由**控制功能**接收；步骤的执行主体仍是 NCF。

**权限允许：**NCF 须按 RFC 6665、RFC 4575 处理请求，缓存订阅信息，依 §6.3.4.3 生成通知包，并按 TS 24.229 发 SIP NOTIFY 给已订阅的 MCPTT 客户端。若这是收到的**首个来自 MCPTT 客户端的 SIP SUBSCRIBE**，NCF 还须按 §10.1.3.5.3 向组会话中的控制 MCPTT 功能订阅会议事件包。这里因受理订阅而发送的通知，和[参与者增减时发给订阅者的通知](conference-ncf-notify-membership-change.md)有不同的触发条件。

**广播组呼要另读：**本条末段把接收 SUBSCRIBE 和产生响应的主体都写成**控制功能**。它按 TS 24.229 生成并发送 SIP 480 (Temporarily Unavailable)，并在 Warning 头中按 §4.4 填入 `105 subscription not allowed in a broadcast group call`。不能只凭这一段在 NCF 小节内，就把这个动作改派给 NCF。另见[控制侧订阅准入](conference-control-subscription-admission.md)。

对照[控制功能发往伙伴组 NCF 的 SUBSCRIBE](conference-control-subscribe-to-partner-groups.md)：发送侧 §10.1.3.4.3 写 `<mcptt-calling-group-id>`，本页接收侧检查写 `<mcptt-calling-user-id>`。两处不能当作同一个字段，也不足以解释中间是否转换。各角色和订阅方向见[会议事件包的角色分工](conference-event-subscription-roles.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.5.1。
