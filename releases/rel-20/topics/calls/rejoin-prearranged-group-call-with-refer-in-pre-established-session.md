# 预建立会话内重入预安排组呼：REFER 的 Refer-To 要写什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.4.2，MCPTT 客户端在预建立会话内重入正在进行的预安排组呼。重入目标写在 SIP REFER 的 Refer-To；会话类型写在该 URI 的 headers 部分所携带的正文里。

## 两个触发条件任选其一：客户端发 REFER

客户端收到用户请求，要重入预建立会话内正在进行的 MCPTT 通话；或者，客户端因从无覆盖区返回而被触发。

客户端须按 RFC 3515 [25]（经 RFC 6665 [26] 和 RFC 7647 [27] 更新）以及 TS 24.229 [4] 的 UE 流程构造 SIP REFER。返回覆盖区这一分支不以用户再次点击为前提。（§10.1.1.2.4.2；首段：两个触发条件及 SIP REFER 的规范依据）

## 沿用预建立会话始发流程，重入补充的是内层步骤 3

客户端构造这条重入 REFER。

先按 §10.1.1.2.2.1 的预安排组呼始发流程处理，其中的 REFER 是在 SIP 对话之外构造的。§10.1.1.2.4.2 点名补充的是该流程引用的 §10.1.2.2.2.1 步骤 3，不是 §10.1.1.2.2.1 自己的第 3 项。（§10.1.1.2.4.2；第二段引导句；回查其引用的 §10.1.1.2.2.1 的 REFER 和步骤引用）

## Refer-To 标明要重入的 MCPTT 会话

填写这条 SIP REFER 的 Refer-To 头字段。

须在 Refer-To 中放入要重入的 MCPTT 会话标识的 URI。它标识的是哪一次会话，不只是哪个组；这里限定的是 Refer-To，不是这条 REFER 的 Request-URI。（§10.1.1.2.4.2；第二段第 1) 项）

## Content-Type 和 body 都在 SIP URI 的 headers 部分

在 Refer-To 的 SIP URI 中标明正文类型和会话类型。

URI 的 headers 部分须含 Content-Type，给同一部分中 hname 为 `body` 的参数标明 MIME 类型 `application/vnd.3gpp.mcptt-info+xml`。该 `body` 参数须含 `<mcpttinfo>` → `<mcptt-Params>` → `<session-type>`，末项值为 `prearranged`。只在外层 REFER 设置 Content-Type 并不满足这里对 URI 内字段的要求。（§10.1.1.2.4.2；第二段第 2) 项：URI headers 部分、body 的 MIME 类型及 XML 层次）

## 适用边界

本款讲客户端构造重入请求，没有规定客户端怎样感知覆盖恢复，也没有规定物理下一跳、ACK 或重入一定成功。不要把按需重入 INVITE 的 Request-URI 规则套在这里。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [先区分已建的会话和在其中发起的通话。](on-network-pre-established-session-setup-and-media-activation.md)
- [对照 Stage 2：通知组呼状态与构造重入 REFER 是不同问题。](mbms-group-status-for-unicast-call-late-entry-or-rejoin.md)
- [对照新发起组呼的 resource-lists URI 写法](originate-prearranged-group-call-over-pre-established-session-at-client.md)
- [对照按需会话重入时改写的 Request-URI](rejoin-on-demand-prearranged-mcptt-group-session-with-initial-invite.md)
