# 聊天组呼尚未进行时，非控制功能何时对 INVITE 回 500、488 或 403？

这条 INVITE 从控制 MCPTT 功能发给组的**非控制 MCPTT 功能**。以下是后者在**聊天组呼尚未进行**时按顺序执行的检查。注 1 说明入站 INVITE 的 `Contact` 含 `isfocus`；第 3 步检查的却是 `Accept-Contact`，不是同一个头字段。

| 步骤 | 什么时候 | 怎么处理 |
|---|---|---|
| 1 | 资源不足导致无法处理请求，或存在拥塞风险 | **可以**用 500 拒绝，并非必须拒绝；未拒绝就继续。关于 500 是否带 `Retry-After`，原文写的是**控制 MCPTT 功能可以**按 RFC 3261 加入该字段，尽管本段的处理主体是非控制功能。 |
| 2 | 媒体参数不可接受，或 SDP offer 没有提供 MCPTT 语音编解码器 | **须回 488**。只有媒体参数可接受**且** offer 提供了该编解码器，才继续。 |
| 3 | `Accept-Contact` 缺少 `g.3gpp.mcptt`，或缺少值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` | **须回 403 并停止后续步骤**。两项都要检查；`Contact` 中的 `isfocus` 不能替代它们。 |
| 4 | 伙伴 MCPTT 系统与 `P-Asserted-Identity` 所标识的主 MCPTT 系统没有互助关系 | **须回 403 并停止后续步骤**，在 `Warning` 头中将警告文本设为 `128 isfocus already assigned`（§4.4）。触发条件是系统间无互助关系，不是另外检测到一次 `isfocus` 冲突。 |

通过这些检查后，再看[优先级检查及何时发送 200 OK](chat-ncf-initial-invite-priority-and-200.md)。若要查这条 INVITE 的头字段由谁填写，见[控制功能发往组成组的请求](chat-control-invite-to-constituent-ncf.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.2 引言、注 1、步骤 1–4。
