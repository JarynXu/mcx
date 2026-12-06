# 组呼 re-INVITE：参与功能收到 2xx 或 403，怎样回给客户端？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.3。始发侧参与 MCPTT 功能（PF）此前已处理来自其服务客户端的组呼 re-INVITE；本节适用于按需会话和预建立会话。这里区分 PF 收到的响应和它给客户端生成的响应。

## 收到 2xx，给客户端生成 200，不是照抄入站状态码

PF 收到针对上述 re-INVITE 的 SIP 2xx 响应。

PF 须按 §6.3.2.1.5.2 生成 SIP 200 (OK)，按 §6.3.2.1.2.1 带上 SDP answer，并把出站 P-Asserted-Identity 设为 PF 自身的公共服务标识（PSI）。Warning 的来源写得更窄：须带上入站 SIP 200 (OK) 中收到的 Warning 头字段。分支入口的用词是 2xx，不能把它和这个字段的来源混为一谈。（§10.1.1.3.1.3；2xx 分支引导句、步骤 1)–4)；对照请求侧步骤 7)、8)）

## 收到 403，生成 403；业务正文有才复制，Warning 也要带回

PF 收到本条所述 SIP 403 (Forbidden) 响应；该分支未写成所有 4xx 响应。

PF 须按 TS 24.229 生成 SIP 403。收到的 403 若含 `application/vnd.3gpp.mcptt-info+xml` 正文，就须将该正文复制到出站响应；有正文时不是任选是否复制。还须带上入站 403 中收到的 Warning 头字段。这里没有要求给不含该正文的响应补造正文。（§10.1.1.3.1.3；403 分支引导句、步骤 1)–3)）

## 两条分支都向客户端回响应，然后与媒体面交互

PF 已为对应的成功或拒绝分支构造出站响应。

成功时按 TS 24.229 向 MCPTT 客户端发送生成的 200，拒绝时按同一规范向客户端转发 403。两条分支接下来都须按 TS 24.380 与媒体面交互。拒绝分支也有这一步；媒体面交互本身不证明媒体已经建立。（§10.1.1.3.1.3；2xx 分支步骤 5)–6)；403 分支步骤 4)–5)）

## 适用边界

两个响应分支的引导句都回指“步骤 7)”，但请求侧步骤 7) 写 Resource-Priority，转发 re-INVITE 的是步骤 8)。成功分支称上述请求为 SIP re-INVITE，403 分支原文写 SIP INVITE；保留这些字面差别，不能据此推导第二次发起请求。这里没有给出其他错误响应或 ACK 的路由规则。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照按需组呼的初始 INVITE：它另有会话标识映射、定时器和不同的错误分支。](handle-originating-on-demand-group-invite-response-at-participating-function.md)
- [回到客户端：查它在请求升级组呼优先状态时如何处理返回的响应。](upgrade-ongoing-prearranged-mcptt-group-call-to-emergency-or-imminent-peril.md)
- [回看是哪条出站 re-INVITE 得到响应](forward-client-reinvite-with-session-specific-sdp-at-participating-function.md)
- [对照收到客户端请求时的本地门槛](admit-served-client-group-reinvite-at-participating-mcptt-function.md)
- [区分始发侧处理 403 与被叫侧缺 isfocus 的 403](check-incoming-prearranged-group-invite-at-terminating-participating-function.md)
