# 聊天组呼控制功能给 re-INVITE 回 200 时，何时带 Warning 149，收到哪个 ACK 才继续？

控制 MCPTT 功能处理聊天组呼的 re-INVITE。进入本节的 200 (OK) 响应步骤时，须按 TS 24.229 及 §6.3.3.2.1 的补充规定携带 SDP answer。步骤 9 只列一项例外：**先前在步骤 6)a)i) 已执行 §6.3.3.1.8**，则本步不再要求携带 answer，不是禁止携带。200 的 `Supported` 头须含 `tdialog` 选项标签（RFC 4538）。

**Warning 149 看的是哪项业务请求。** 步骤 11–13 分别列出下表三种情形。指示元素均来自收到的 re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文；每一行规定的结果都是在 **200 (OK)** 的 `Warning` 头中按 §4.4 填写 `149 SIP INFO request pending`。

| 来件指示 | 同时满足的条件 |
|---|---|
| `<alert-ind>` 为 `true` | 依 §6.3.3.1.13.1，这次**发起** MCPTT 紧急告警的请求未经授权。 |
| `<alert-ind>` 为 `false` | 依 §6.3.3.1.13.3，这次**撤销** MCPTT 紧急告警的请求未经授权。 |
| `<imminentperil-ind>` 为 `true` | 这次紧迫险情组呼请求**已获授权**，且组的进行中紧急状态为 `true`。注 5 的解释是，组内已有优先级更高的紧急呼叫，紧迫险情这一请求未获准，但呼叫按紧急优先级获准。 |

第三行是**步骤 13 的字面条件**。同一版本的[步骤 8](chat-control-reinvite-priority-check-and-peril-diversion.md)又规定，只要含紧迫险情指示，就转入 §10.1.2.4.1.3 并跳过其余步骤。因此不能从这两项得出一个“先转出，再回来执行第 13 步”的流程。

步骤 14–15 要求先按 TS 24.380 与媒体面交互，再按 TS 24.229 把 200 发给 MCPTT 客户端。**后续触发点是收到 ACK，不是发出 200。** 控制功能已向发起重邀的 MCPTT 客户端发送带上述 Warning 的 200，且确实收到对这个 200 的 SIP ACK 时，才由此段要求执行 §6.3.3.1.18。Warning 文本本身不能证明 ACK 或 INFO 已经到达。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.2 步骤 8–15、注 5 及 ACK 段。本页处理重邀；[初始聊天组呼 INVITE 的 149 和 ACK](chat-control-invite-warning-149-ack-and-notify.md)另有条件。
