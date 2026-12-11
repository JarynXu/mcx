# 按需聊天组呼里，控制功能邀请一个组成组时，INVITE 的请求行、头字段和正文各填谁？

这条 INVITE 由**控制 MCPTT 功能**生成，发往**为目标组成组服务的非控制 MCPTT 功能**。请求行标识收件的功能，业务正文才标识组。要判断哪些组成组需要邀请，见[新建聊天组会话时的选择条件](chat-controlling-invite-session-capacity-and-implicit-affiliation.md)。

| 出站 INVITE 的位置 | 规定取值 |
|---|---|
| 请求行 `Request-URI` | 为目标组成组服务的**非控制功能**的公共服务标识（PSI）。 |
| `P-Asserted-Identity` 头 | 发起这条 INVITE 的**控制功能**的 PSI。 |
| 正文 `<mcptt-request-uri>` | **非控制功能服务的组成组**的组标识。 |
| 正文 `<mcptt-calling-group-id>` | **控制功能服务的组**的组标识。 |

两个组标识都须放在 `application/vnd.3gpp.mcptt-info+xml` 正文里；不要把 SIP 请求行的 PSI 填进正文的 `<mcptt-request-uri>`。

**跨信任域时怎么走？** 若非控制功能位于不同信任域的伙伴 MCPTT 系统，上述目的 PSI 可以标识伙伴系统的入口 MCPTT 网关；主系统也可以经自己的出口 MCPTT 网关转发请求。前者说的是 PSI 可以指谁，后者说的是主系统可选哪条路径。本规范没有规定控制功能如何确定非控制功能或伙伴网关的 PSI，也没有规定主系统如何经出口网关选路。

控制功能须按 §6.3.3.1.2 生成请求，在 `Recv-Info` 头中填 `g.3gpp.mcptt-floor-request`。出站 SDP offer 须以**从始发网络收到的 INVITE 中的 SDP offer** 为依据，遵循 §6.3.3.1.1。控制功能随后按 TS 24.229 将 INVITE 发往非控制功能。本步骤没有要求逐字复制整份 SDP；`Recv-Info` 中的值也不能当作已经发出或获准的话权请求。

响应与后续话权请求见[控制功能收到 INVITE 的 200 或话权 INFO 时怎么处理](chat-control-constituent-invite-200-and-floor-info.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.1A 请求段步骤 1–7、注 1–4。
