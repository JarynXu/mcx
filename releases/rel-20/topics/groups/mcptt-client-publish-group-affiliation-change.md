# MCPTT 客户端变更组归属：PUBLISH 发给谁，退一个组和退全部怎么区分？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.1.2：客户端用 SIP PUBLISH 表达目标用户在目标客户端对哪些组感兴趣。这是变更请求，不是已归属的证明。

## 何时发：表达、撤回或续报组兴趣，也可替另一用户发强制模式请求

客户端要表达用户对一个或多个组感兴趣或不再感兴趣，或按位置条件、功能别名激活／去激活条件表达相应变化。

本程序也用于两种情况：一是 §9.2.1.3 的 SIP NOTIFY 已报告某组为 affiliated，且其中的有效期即将届满，需要表明仍感兴趣；二是向另一 MCPTT 用户提出强制模式的归属状态变更。上述目的可组合。除下一项规定须拦下的手动请求外，客户端按本条生成并发送 SIP PUBLISH。（§9.2.1.2；开头目的清单及生成 PUBLISH 的规定、条末发送规定）

## 手动退组：规则实际触发了归属，且该组禁止手动退，才按本条拦下

用户表示在此客户端不再对某些组感兴趣。客户端须先查 MCPTT 用户配置档中 OnNetwork 下 GroupList 的对应组条目。

若该组原先因满足规则而激活归属，且对应条目的 anyExt 中 manual-deaffiliation-not-allowed-if-affiliation-rules-are-met 为 true，客户端必须抑制用户的请求。注 1 说可以向用户显示提示，不要求一定提示。不能只看到配置值为 true，就忽略该归属的触发原因。（§9.2.1.2；手动退出时的配置检查及两个并列条件、NOTE 1）

## Request-URI 找发起侧参与功能，目标用户 ID 则在消息体里

构造本程序的 SIP PUBLISH，包括强制模式下目标是另一用户的情形。

Request-URI 必须是服务该发起用户的发起侧参与 MCPTT 功能的公共服务身份（PSI）。同时必须带 application/vnd.3gpp.mcptt-info+xml 消息体，把其中的 mcptt-request-uri 设为目标用户的 MCPTT ID。P-Preferred-Service 头还须携带 MCPTT 的 ICSI 值 urn:urn-7:3gpp-service.ims.icsi.mcptt。路由到参与功能，不等于把 SIP 请求直接寻址到目标用户。（§9.2.1.2；步骤 1)–3)）

## 目标客户端上一个感兴趣的组都不剩：Expires 设为 0

以目标用户在目标客户端上的全部组判断，而不是只看这次退出了几个组。

不再对任何组感兴趣时，客户端必须设 Expires: 0。注 2 说明此时不要求带 application/pidf+xml；这里省的是 PIDF，不是步骤 2) 必带的 MCPTT 信息体。如果退出一个组后仍对其他组感兴趣，应走下一项，而不是发 Expires: 0。（§9.2.1.2；步骤 2)、4) 和 5) 的分支条件、NOTE 2）

## 只要还对至少一个组感兴趣：发送完整兴趣列表，不只发改动项

目标用户在目标客户端上仍对至少一个 MCPTT 组感兴趣。

必须设 Expires: 4294967295（注 3：即 2³²−1），并带 §9.3.1 所述的 application/pidf+xml。体中列全该用户在该客户端上感兴趣的组，标明目标客户端的 MCPTT client ID；affiliation 元素不得带 status 或 expires 属性，presence 根元素的子元素 p-id 必须取全局唯一值。SIP 头的 Expires 与组元素的 expires 属性不能混为一谈。（§9.2.1.2；步骤 5)a)、b)i)–iv)、NOTE 3）

## 一次刷新也能带 PIDF，并不总是无消息体续期

一个或多个组的到期时间需要刷新。

注 4 专门指出这里与 RFC 3903 的区别：刷新时可能携带 application/pidf+xml，借助这个消息体，一条消息可以刷新多个组的归属，或一次退出多个组。具体一次请求须带哪些体，仍看步骤 2)、4)、5) 的条件。（§9.2.1.2；步骤 2)、4)、5)、NOTE 4）

## 适用边界

这里只讲客户端的请求，不据此判断服务器是否接受、各组的实际有效期或订阅方收到的状态；给另一用户发送协商模式请求另见 §9.2.1.4。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [另读 Stage 2：客户端发起显式归属后，组策略和状态确认如何处理](group-affiliation-trigger-policy-check-and-status-confirmation.md)
- [查组归属模式与客户端前提](distinguish-explicit-and-implicit-mcptt-group-affiliation.md)
- [查协商模式下请求方和目标客户端各做什么](mcptt-negotiated-affiliation-message-and-consent.md)
