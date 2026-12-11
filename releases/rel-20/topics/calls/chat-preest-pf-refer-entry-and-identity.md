# 预建立会话里用 REFER 发起聊天组呼，参与功能从哪里认组、认人？

**组看资源清单，主叫看 `P-Asserted-Identity`。** 这是 3GPP TS 24.379 V20.1.0（Rel‑20，Stage 3）§10.1.2.3.2.1 的参与 MCPTT 功能接收流程。

参与功能按三项条件识别这类 REFER：

1. `Refer-To` 里的 `cid` URL（RFC 2392）指向 `application/resource-lists+xml` 正文（RFC 5366）。其中 `<resource-lists>/<list>/<entry>` 的 `uri` 属性是标识聊天组的 SIP URI。
2. **这个 SIP URI 的 headers 部分**有名为 `body` 的参数，里面的业务正文把 `<session-type>` 设为 `chat`。接收条件第 2 项的正文类型按原文写作 `application/vnd.3gpp.mcptt-info`；后续步骤 7–9 写作 `application/vnd.3gpp.mcptt-info+xml`。
3. `Content-ID` 头取上述 `cid` URL。这三项描述流程入口，没有给缺少其中一项的请求指定统一错误码。

| 参与功能检查什么 | 对这个 REFER 怎么处理 |
|---|---|
| 资源不足以处理请求，或有拥塞风险（步骤 1、注 1） | **可**回 SIP 500，`Retry-After` 也可选（RFC 3261）；这样拒绝后不继续。若上述业务正文的 `<emergency-ind>` 或 `<imminentperil-ind>` 为 `true`，且按 §6.3.2.1.8.1 已获准发起优先呼叫，本地策略可选择接受。 |
| 主叫是谁（步骤 2、3，注 2） | 须取 `P-Asserted-Identity` 中的公共用户身份，查服务授权时建立的 MCPTT ID 绑定（§7.3）。查不到或绑定已过期，须回 **404**，`Warning` 文本为 `141 user unknown to the participating function`（§4.4），并停止。 |
| 本地策略是否允许该用户发起聊天组呼（步骤 4） | 若不允许，须回 **403**。按 §4.4.2 填写的 `Warning` 文本是 `108 user not authorised to make group calls`。本步骤检查聊天组呼权限，但文本没有 `chat`。 |

继续处理时，参与功能须沿 `Refer-To` 的 `cid` 读取清单条目的 `uri`，取出组标识（步骤 5）。不要把这个组标识与查主叫用的公共用户身份混在一起。

[检查同时组呼数、优先呼叫授权与组归属](chat-preest-pf-refer-limits-and-acceptance.md)；[客户端如何构造这个 REFER](chat-preest-refer-eligibility-and-addressing.md)；[对照按需 INVITE 的入口](chat-pf-orig-invite-admission-and-identity.md)。依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.3.2.1 接收条件 1–3、步骤 1–5 及注 1–2。
