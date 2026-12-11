# 按需聊天组呼的初始 INVITE 什么时候带功能别名和用户请求的优先级？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.1：用户请求发起或加入按需聊天组呼，MCPTT 客户端进入构造初始 SIP INVITE 的步骤 13)。

这两项各有条件。功能别名看**本次是否要带一个已激活的别名**；应用优先级看**用户是否提出了请求**。

| 条件 | 客户端在 `<mcptt-Params>` 中填写什么 |
|---|---|
| 客户端知道有已激活的功能别名，且本次初始 INVITE 要带一个已激活的别名 | 在 `<anyExt>` 里带 `<functional-alias-URI>`，填所用别名的 URI（步骤 13e）。知道有激活的别名，并不等于每次都要发送。 |
| MCPTT 用户提出了应用优先级请求 | 在 `<anyExt>` 里带 `<user-requested-priority>`，照填用户给出的值（步骤 13f）。这个字段表达请求，不表示该值已经获准。 |

## 适用边界

步骤 13)e)–f) 没有给出应用优先级的默认值，也没有规定将它换算为 SIP Resource-Priority 头；两项条件分别判断。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.1 步骤 13)e)–f)。

相关：[同一正文里，组、客户端和用户的 ID 谁来写？](chat-ondemand-invite-body-identities.md)；[组重组时还要填哪一个组 ID？](chat-ondemand-invite-regroup-constituent.md)。
