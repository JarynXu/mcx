# 预建立聊天组呼的 REFER 内，客户端 ID、成员组、功能别名和应用优先级分别怎么填？

目标聊天组已经写在资源清单的 `<entry uri="…">` 中。下面这些字段写在**该条目 URI 的 `body` 参数内**。§10.1.2.2.2.1 步骤 3)c)ii) 把信息正文写作 `application/vnd.3gpp.mcptt-info`，此处的字面类型没有 `+xml`。

在该正文的 `<mcpttinfo>` → `<mcptt-Params>` 下，客户端须把 `<session-type>` 设为 `chat`，把 `<mcptt-client-id>` 设为发起端的 **MCPTT 客户端 ID**。

**重组时才需要补充成员组。** 如果目标标识对应临时组，或对应基于预配置组的重组，客户端须将 `<associated-group-id>` 设为自己所属的一个组成组的 MCPTT 组 ID。目标组标识仍在外层条目的 `uri` 中。注 3 说明：用户选了临时组标识（TGI）或基于预配置组的重组标识，而自己属于多个组成组时，客户端从中选一个；本条没规定排序。注 2 区分客户端怎么获知重组：用户作为成员的 MCPTT 组被编成临时组，见 TS 24.481；用户既是成员又已归属的组被纳入基于预配置组的重组，见本规范 §16。

两个扩展字段的触发条件不同：

- 客户端知道有已激活的功能别名，**且**本次 REFER 要带一个激活别名时，须在 `<anyExt>` 中把 `<functional-alias-URI>` 设为所用别名的 URI。注 4 指向 §9A.2.1.3，说明客户端怎样获知某个 MCPTT ID 已激活的别名。
- 用户请求了应用优先级时，须在 `<anyExt>` 中把 `<user-requested-priority>` 设为用户提供的值。这一项没有规定将该值换算为 SIP 的 `Resource-Priority`。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.2.1，步骤 3)c)ii)A)–E) 及注 2–4。

相关：[会话、资源清单和目标聊天组怎样寻址](chat-preest-refer-eligibility-and-addressing.md)；[同一条目内的 SDP 和位置报告](chat-preest-refer-sdp-floor-and-location.md)；[紧急状态与 SIP 资源优先级另按什么条件处理](chat-preest-refer-priority-permission-and-state.md)。
