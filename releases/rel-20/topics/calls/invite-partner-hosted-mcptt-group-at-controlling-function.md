# 邀请伙伴系统的一整个组：INVITE 发给谁，两个组 ID 分别填谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.1.2，预安排组呼。控制 MCPTT 功能邀请的是伙伴 MCPTT 系统拥有的组；本页从生成 SIP INVITE 写到向伙伴系统发送。

## 请求的目的地与发送方是两个服务身份

控制 MCPTT 功能向伙伴系统的组发起邀请。

控制功能须按 §6.3.3.1.2 生成 SIP INVITE。请求行的 Request-URI 须填为伙伴组提供服务的非控制 MCPTT 功能的公共服务标识（PSI）；P-Asserted-Identity 则须填发送方自身，即控制 MCPTT 功能的 PSI。（§10.1.1.4.1.2；步骤 1、2、3：生成 INVITE、Request-URI 与 P-Asserted-Identity）

## 跨信任域：伙伴入口可以是地址，本系统出口可以是途经点

非控制 MCPTT 功能位于伙伴系统，伙伴系统与主系统不在同一信任域。

注 1 说明，目的 PSI 可以标识伙伴系统的入口 MCPTT 网关；注 2 另说主系统可以把请求经本系统的出口 MCPTT 网关路由到伙伴系统。规范未规定控制功能如何确定非控制功能或伙伴网关的 PSI，也未规定主系统如何经出口网关路由。（§10.1.1.4.1.2；步骤 2 后的注 1–4：伙伴侧入口、主系统出口及两项范围说明）

## 正文里一个是受邀组，一个是主叫组

控制功能编写出站 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文。

它须将 `<mcptt-request-uri>` 设为伙伴系统中由非控制功能托管的受邀组 ID，将 `<mcptt-calling-group-id>` 设为本控制功能服务的组 ID。前者虽然也叫 request-uri，填的是组 ID，不是 SIP 请求行里的服务 PSI。（§10.1.1.4.1.2；步骤 4(a)、4(b) 与步骤 2：正文两项组标识和请求行目的地址）

## 声明可接收的话权请求，基于来话媒体提议发出邀请

控制功能准备将这条 INVITE 发往伙伴系统。

须带上 `Recv-Info: g.3gpp.mcptt-floor-request`。步骤 6 留空（void）。出站 INVITE 须包含按 §6.3.3.1.1、基于始发网络来件 SIP INVITE 中的 SDP offer 形成的 SDP offer；控制功能随后须按 TS 24.229 向伙伴系统发送请求。（§10.1.1.4.1.2；步骤 5–8：Recv-Info、void、SDP offer 来源和发送方向）

## 适用边界

本页说明发出的邀请；伙伴系统收到后的响应和后续媒体处理不属于这八步。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [上游对照：始发参与功能接到按需组呼邀请时，怎样找控制功能？](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [始发客户端的初始 INVITE 又把哪些身份写进正文？](compose-on-demand-prearranged-group-invite-body-at-client.md)
- [对照发给单个用户的邀请：目标 PSI 和用户 ID 分开](address-prearranged-group-invite-to-user-at-controlling-function.md)
- [查伙伴组的 403、200 与话权请求如何处理](handle-partner-group-invite-response-and-floor-info-at-controlling-function.md)
