# 重入预安排组呼时，控制功能何时回 200，谁收到成员加入通知？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.5.1。控制 MCPTT 功能（CF）收到重入用的 SIP INVITE，其 Request-URI 含正在进行的 MCPTT 会话标识。请求已通过前序处理，进入成功应答步骤。

## 200 中的 SDP 回答本次重入邀请

CF 须按 §6.3.3.2.3.2 生成 SIP 200 OK，并按 §6.3.3.2.1 在响应中放入 SDP answer，回答这条入站 INVITE 的 SDP offer。（§10.1.1.4.5.1；步骤 11)–12)）

## 生成 200 不等于已经把它发出

CF 须按 TS 24.380 §6.3 与媒体面交互。注 3 明确了先后：所引起的媒体面处理完成后，CF 才按 TS 24.229 向发起重入邀请的 MCPTT 客户端发送该 200 OK。（§10.1.1.4.5.1；步骤 13)–14)、注 3）

## 通知的是会议事件包订阅者

给邀请方发送 200 后，CF 须按 §6.3.3.4 生成成员加入通知，说明发起邀请的 MCPTT 用户已加入本次组呼，再按 TS 24.229 逐一向已订阅会议事件包的 MCPTT 客户端发送 SIP NOTIFY。（§10.1.1.4.5.1；步骤 14)–16)）

## 通知可用间接内容引用

组文档可能很大。注 4 允许按 RFC 4483 使用间接内容引用（content-indirection）发送通知，不要求每条 NOTIFY 都用这种方式。（§10.1.1.4.5.1；步骤 15) 与 16) 之间的注 4）

## 适用边界

这些步骤不要求向未订阅会议事件包的组成员发送加入通知，也没有规定媒体面的内部实现。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查客户端怎样构造按需重入 INVITE](rejoin-on-demand-prearranged-mcptt-group-session-with-initial-invite.md)
- [对照由控制功能主动邀请客户端迟入的情形](cf-initiate-late-entry-after-affiliation-or-coverage-return.md)
