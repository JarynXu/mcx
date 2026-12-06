# 用预建会话发起预安排组呼：REFER 在对话外发，组 ID 放在哪？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.2.1。MCPTT 用户给出预安排组的组标识，请求在预建会话上建立组会话。以下是始发客户端的处理，不是重新加入正在进行的组呼。

## 先查组文档：提示是建议，停止是要求

收到用户请求后，客户端须检查目标组的组文档中，元素 `<list-service>` 内是否有 `<preconfigured-group-use-only>`。

仅就此项检查而言，元素存在且值为 `true` 时，客户端宜提示用户该组不允许呼叫，同时须跳过本节余下流程，不再按本节生成 REFER。（§10.1.1.2.2.1；首段；配置为 true 时的 1)、2)）

## 借用既有会话，不是在既有对话里发 REFER

组文档检查没有让始发客户端停止，客户端继续建立预安排组会话。

客户端须在 SIP 对话外生成 REFER，遵循 RFC 3515（经 RFC 6665、RFC 7647 更新）及 TS 24.229 的 UE 过程。构造请求时按 §10.1.2.2.2.1 办理，并对该条步骤 3) 应用本节列出的三点说明。（§10.1.1.2.2.1；配置检查后的 REFER 段及紧随其后的步骤引用）

## Request-URI 找会话，Refer-To 指清单，清单条目标识组

构造初次发起的对话外 REFER，沿用被引用过程的寻址，并替换步骤 3) 的组标识。

REFER 的 Request-URI 是预建会话的会话标识；Refer-To 的 `cid` URL 指向 `application/resource-lists+xml` 正文。在该正文的 `<resource-lists>` → `<list>` → `<entry>` 中，条目的 `uri` 属性须设为目标预安排组标识。组 ID 不是 REFER 的 Request-URI。（§10.1.1.2.2.1；引用 §10.1.2.2.2.1 的过程（步骤 1)、2)、3)）；本节对步骤 3) 的说明 1)）

## 把 prearranged 写入条目 URI 内嵌的业务正文

填写资源清单条目 SIP URI 的 headers 部分。

在 hname 为 `body` 的参数里，业务正文中的 `<session-type>` 须为 `prearranged`。本节对该正文的字面写法是 `application/vnd.3gpp.mcptt-info`，没有 `+xml`；不要把这个内嵌字段写成 REFER 自身的头字段。（§10.1.1.2.2.1；对步骤 3) 的说明 2)；对照被引步骤 3)c) 的 body 参数）

## 用户要求发起广播组呼时，才触发广播附加过程

用户此次请求发起的是广播组呼。

客户端还须执行 §6.2.8.2 的广播组呼过程。本项是对被引步骤 3) 的第三点说明，并非每次预安排组呼都按广播处理。（§10.1.1.2.2.1；对步骤 3) 的说明 3)）

## 归属后由用户重新发起，不是遇到任何失败都重发

组会话建立因用户尚未归属目标组而失败，且已发送的 REFER 把 `<remotely-initiated-call-request-ind>` 设为 `true`。

本节注释说明：用户归属目标 MCPTT 组后重新发起会话。两个条件缺一不可；该注没有要求客户端在收到某类失败响应时自行重发 REFER。（§10.1.1.2.2.1；末尾 NOTE）

## 适用边界

本节借用 §10.1.2.2.2.1 的过程，并改写其中步骤 3) 的组呼细节。它没有把发出 REFER 等同于建立成功，也没有在归属失败的注中指定 SIP 响应码或自动重试。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照按需发起：初始 INVITE 的 Request-URI 是什么？](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)
- [先查预建会话：建立会话与激活组呼媒体有何区别？](on-network-pre-established-session-setup-and-media-activation.md)
- [查被叫如何处理预建立会话中的组呼 re-INVITE](receive-prearranged-group-call-on-unassociated-pre-established-session.md)
- [对照已有组呼重入时 Refer-To 怎样改写](rejoin-prearranged-group-call-with-refer-in-pre-established-session.md)
