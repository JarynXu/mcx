# 控制功能撤销组紧迫险情后，发给谁的 200 能证明什么？

组内没有通话时，控制 MCPTT 功能（CF）处理[获准的组紧迫险情撤销请求](group-imminent-peril-cancel-controller-admission-and-state.md)。它要完成两件事：把变更通知其他已归属成员，并答复原来的撤销请求。这些 SIP MESSAGE 不属于同一笔事务。

**通知。** CF 为**每一名其他已归属该组的成员**生成一条撤销通知 MESSAGE，按 TS 24.229 发往该成员的终止侧参与 MCPTT 功能。按 §6.3.3.1.11 构造时，SIP `Request-URI` 指向与目标成员 MCPTT ID 关联的终止侧参与功能的公共业务标识（PSI）。通知的 `application/vnd.3gpp.mcptt-info+xml` 正文区分三个标识和一个状态：

| 正文字段 | 取值 |
|---|---|
| `<mcptt-request-uri>` | 本条通知的目标成员的 MCPTT ID。它不是 SIP 请求行的 PSI。 |
| `<mcptt-calling-group-id>` | 紧迫险情状态发生变化的 MCPTT 组标识。 |
| `<mcptt-calling-user-id>` | 从收到的撤销 MESSAGE 的同名字段复制，不随通知的收件人改变。 |
| `<imminentperil-ind>` | `false`。 |

**答复。** 发送各成员的通知后，CF 按 TS 24.229 为**入站撤销 MESSAGE**生成 SIP 200 OK，发往**发起侧参与 MCPTT 功能**。该步骤没有把逐一收到终止侧响应列为前提。CF 收到自己发出的通知 MESSAGE 的 2xx、4xx、5xx 或 6xx 时，另外按 TS 24.229 处理；本条没有给出这些响应的转发或重试规则，也未列出 3xx。发起侧的 200 不是所有被通知终端的回执，不能证明用户都看到了提示。

终端如何区分“回 200”和“更新本地组状态”，见[撤销通知的客户端处理](group-imminent-peril-cancel-client-notification.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.6.1、§10.1.6.4.1.1 步骤 6–8 及末段；通知的请求行和目标成员、组标识见 §6.3.3.1.11 步骤 4、7–8。
